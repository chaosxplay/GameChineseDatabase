# GCDB 数据模型（初步设计）

- 状态：Draft
- PostgreSQL 具体表结构见 [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)。

## 1. 设计目标

数据模型服务于中文游戏资料整理、规范化、网站检索和社区共同维护。模型以游戏文本资料为中心，并保留 ROM 命名识别和模拟器兼容映射所需的元数据；不围绕 ROM 文件托管、刮削匹配或第三方数据分发设计。

核心实体分为六组：

1. 游戏资料：Game、GameName、GameNameUsage、GameDescription、GameRelease。
2. 分类和厂商：Platform、Region、Language、Genre、Company 及关联表。
3. 普通 ROM 识别：ROMRecord、ROMName、ROMHash。
4. 街机识别：Emulator、EmulatorVersion、DatDefinition、ArcadeMachine、ArcadeRomSet、ArcadeSetDependency。
5. 兼容与媒体：CompatibilityMapping、GameMedia。
6. 来源和社区：DataSource、SourceAssertion、EditSuggestion、EditRevision。

## 2. 身份与关系

- Game 使用稳定、永久的 UUID 内部 ID，不使用标题或第三方 ID 作为主键。
- 一个 Game 可以有多个 GameName、GameDescription 和 GameRelease。
- 一个 GameRelease 对应明确的平台，可关联零个或多个 ROMRecord。
- 一个 ROMRecord 可有多个名称和校验值。
- 街机 Game、ArcadeMachine 和 ArcadeRomSet 是不同层次：一个 Game 可以关联多个机器条目；一个机器条目可对应不同 DAT 命名空间下的多个 Set。
- CompatibilityMapping 必须绑定明确的模拟器/核心版本或 DAT 依据。
- Game、发行版本、ROM 识别记录和街机 Set 的 ID 相互独立。

## 3. Game 与多语言名称

Game 表示游戏本体，不绑定单一平台。多语言名称放入 GameName：

- game_id
- language_code（如 zh-CN、zh-TW、en、ja）
- script_code（可空，如 Hans、Hant）
- origin_region_id（可空，表示名称来源/原始市场，不限制实际使用地区）
- name、normalized_name
- name_type
- is_preferred
- verification_status
- source_id、evidence_url

名称管理区分“名称角色”和“名称来源/性质”：

- 对中文名称，is_preferred=true 的唯一记录是 GCDB 中文标准名称；同一 Game 的每种中文文字体系（script_code）最多一个标准名称，不因 zh-CN、zh-TW 等地区语言标签不同而重复设置；同一文字体系下其他地区的官方译名作为 regional_official 中文别名保存。标准名称优先采用有可靠证据的官方中文译名；没有官方中文译名时，再依据项目命名规则和可核验资料确定。
- 除中文标准名称以外的所有中文译名统一作为中文别名保存。一个游戏可以有多个中文别名，同一语言、文字体系或地区下也不限制数量。别名不因其本身是其他地区的官方译名而升级为 GCDB 标准名称。
- 如果不同地区存在不同的官方中文译名，选定一个作为 GCDB 默认标准名称；其他地区官方译名仍作为中文别名保存，并保留其官方性质、来源地区和证据。
- name_type 记录名称的来源/性质，例如 official、regional_official、community、historical、transliteration、fan_translation；它不决定中文名称是否为 GCDB 标准名称。中文名称的标准/别名角色由 is_preferred 表达。
- 简体中文和繁体中文分别维护标准名称；中文别名均参与站内搜索和详情页名称展示，但默认列表及详情页标题展示标准名称。

GameNameUsage 单独记录名称的实际使用范围：地区、使用类型、普及程度、使用时期、备注及来源证据。一个别名可在多个地区使用，不必重复创建名称记录。普及程度可分 widespread、common、limited、uncertain，必须有可追溯证据；不能凭单条来源自动判定为广泛通用。

多语言简介独立放在 GameDescription，避免将不同语言的简介混在 Game 单一字段中。

## 4. GameRelease、平台与厂商

GameRelease 表示游戏在特定平台、地区和发行版本下的发行资料，包含平台、地区、发行日期/年份、版本、Edition、产品编号等字段。

平台和地区使用独立字典。开发商和发行商统一使用 Company 实体，通过 GameCompany 或 GameReleaseCompany 关联，并用 role 区分 developer、publisher。游戏类型通过 GameGenre 多对多关联。

移植版、重制版、复刻版和合集应根据作品身份及发行事实判断是否独立建档，并通过明确的游戏关系扩展模型关联；不能仅凭标题相似自动合并。

## 5. 普通 ROM：ROMRecord、ROMName 与 ROMHash

ROMRecord 是识别资料，不是文件存储对象。建议记录：

- game_release_id（可空，待确认时不强行关联）
- platform_id
- rom_kind（cartridge、disc、multi_file、bios、other）
- region_id、revision、edition
- standard_code、standard_version
- verification_status

普通 ROM 的 GCDB 规范名称遵循 GRNS，使用英文且与界面语言无关。ROMName 保存原始名称、GCDB 规范名称、No-Intro/Redump 等来源名称，名称类型区分 original、gcdb_standard、no_intro、redump、alias。

街机 Set 名称不混入普通 ROMName，而由 ArcadeRomSet 单独管理。

ROMHash（按需）保存 CRC32、MD5、SHA-1、SHA-256 等校验值及来源、适用文件范围和核验状态。Hash 不放入文件名，也不作为游戏、发行或 ROM 记录的主键。

## 6. 街机识别：GARIS

街机资料至少区分：

- Game：面向用户的游戏本体。
- ArcadeMachine：模拟器定义的机器/游戏条目。
- ArcadeRomSet：特定模拟器/核心及 DAT 版本下的 ROM Set。
- ArcadeSetDependency：BIOS、设备或共享 ROM 等依赖关系。

MAME、FBNeo 等分别使用独立 Emulator 和 DatDefinition 命名空间。Set 短名称逐字保存，唯一性限定在对应 DAT 定义内。Parent/Clone 关系不得跨 DAT 直接复用；BIOS 和设备依赖应结构化记录。

GARIS 不强制街机 ROM 使用 GRNS 普通 ROM 命名规则。

## 7. CompatibilityMapping

兼容映射可指向普通 ROMRecord 或街机 ArcadeRomSet，且每条记录只能指向其中一种目标。映射至少记录：

- 目标 ROM/Set；
- EmulatorVersion；
- DAT 定义（适用时）；
- compatibility_status；
- 版本适用范围；
- 来源、证据和核验时间。

兼容状态：confirmed、source_declared、deprecated、unknown、conflict。兼容结论必须限定具体模拟器/核心及版本或 DAT，不能将单一版本结论推广到所有版本。

## 8. GameMedia

首期只考虑少量封面和游戏截图。媒体记录包含 Game 或 GameRelease 关联、媒体类型、存储键、来源、来源 URL、权利状态、署名和可见状态。GameMedia 不代表可以任意复制第三方图片；每张图片均需核实来源许可。

## 9. 来源与字段证据

DataSource 记录来源名称、地址、条款/许可证、许可状态和署名要求。SourceAssertion 保存字段级来源值、来源记录 ID、URL、版本、获取时间和核验状态。

来源原始值与 GCDB 当前正式展示值分开保存。多个来源发生冲突时保留各自证据，经过规则校验或人工确认后再确定展示值。

## 10. 社区编辑与历史

EditSuggestion 记录目标对象、字段、当前值、建议值、原因、证据、提交者、状态和处理意见。EditRevision 记录正式修改的前后值、修改者、时间、原因、来源及关联建议。

每次正式修改都保留历史；回滚生成新的反向修订，不删除旧记录。高风险操作包括 Game 合并/拆分、平台归属调整、发行版本拆分/合并、首选名称争议性变更、标准版本变更，以及街机 Set、Parent/Clone、BIOS 依赖和兼容范围重大调整。

多态目标字段需要应用层校验；关键业务关系仍应使用明确外键。关键可编辑实体使用 row_version 或乐观锁处理并发。

## 11. 进一步细化

具体字段类型、外键、唯一约束、索引、状态值、删除/合并策略和实施顺序，以 [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) 为当前设计基线。该 Schema 仍为草案，需经过真实游戏、发行、普通 ROM 和街机 DAT 样本验证后才能转化为正式 Django Model 和数据库迁移。
