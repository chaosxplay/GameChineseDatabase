# GCDB 数据模型（初步设计）

- 状态：Draft
- PostgreSQL 具体表结构见 [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md)。

## 1. 设计目标

数据模型服务于中文游戏资料整理、规范化、网站检索和社区共同维护。模型以游戏文本资料为中心，并保留 ROM 命名识别和模拟器兼容映射所需的元数据；不围绕 ROM 文件托管、刮削匹配或第三方数据分发设计。

核心实体分为七组：

1. 游戏与系列资料：Game、GameName、GameNameUsage、Series、SeriesName、SeriesNameUsage、GameSeries、GameDescription、GameRelease。
2. 分类和厂商：Platform、Region、Language、Genre、Company 及关联表。
3. 普通 ROM 识别：ROMRecord、ROMName、ROMHash。
4. 街机识别：Emulator、EmulatorVersion、DatDefinition、ArcadeMachine、ArcadeRomSet、ArcadeSetDependency。
5. 兼容与媒体：CompatibilityMapping、GameMedia。
6. 来源与证据：DataSource、SourceAssertion。
7. 社区：EditSuggestion、EditRevision。

## 2. 身份与关系

- Game 和 Series 均使用稳定、永久的 UUID 内部 ID，不使用标题或第三方 ID 作为主键。
- 一个 Game 可以有多个 GameName、GameDescription 和 GameRelease；一个 Series 可以有多个 SeriesName。
- Game 与 Series 通过 GameSeries 关联，不把系列名称复制到每款成员游戏；一个 Game 可以按实际关系关联一个或多个 Series。
- SeriesName/SeriesNameUsage 与 GameName/GameNameUsage 分开维护，即使系列名称与某款成员游戏的名称相同，也属于不同实体记录。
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
- name_assignment_method（名称确定方式，例如 direct_source、series_inherited、gcdb_rule）
- inherited_from_series_name_id（可空；若名称依据系列官方中文名称继承，关联对应 SeriesName）
- is_preferred
- verification_status
- source_id、evidence_url

名称管理区分“名称角色”和“名称来源/性质”：

- 对中文名称，is_preferred=true 的唯一记录是 GCDB 中文标准名称；同一 Game 的每种中文文字体系（script_code）最多一个标准名称，不因 zh-CN、zh-TW 等地区语言标签不同而重复设置；同一文字体系下其他地区的官方译名作为 regional_official 中文别名保存。标准名称优先采用有可靠证据的官方中文译名；没有官方中文译名时，再依据项目命名规则和可核验资料确定。
- 除中文标准名称以外的所有中文译名统一作为中文别名保存。一个游戏可以有多个中文别名，同一语言、文字体系或地区下也不限制数量。别名不因其本身是其他地区的官方译名而升级为 GCDB 标准名称。
- 如果不同地区存在不同的官方中文译名，选定一个作为 GCDB 默认标准名称；其他地区官方译名仍作为中文别名保存，并保留其官方性质、来源地区和证据。
- name_type 记录名称的来源/性质，例如 official、regional_official、community、historical、transliteration、fan_translation、gcdb_standardized；它不决定中文名称是否为 GCDB 标准名称。中文名称的标准/别名角色由 is_preferred 表达。name_assignment_method 单独记录名称确定方式，例如 direct_source、series_inherited、gcdb_rule，避免把名称来源性质与 GCDB 的命名方法混为一谈。
- 系列官方译名继承规则：当 Game 没有可核实的该文字体系官方中文译名，而其明确所属的 Series 已有可靠证据支持的官方中文标准名称时，可以将系列名称作为该 Game 中文标准名称的命名基础。若单作有独立副标题或作品专属名称，应保留该部分，不得把所有成员作品统一改成系列名称本身。继承记录的 name_assignment_method 设为 series_inherited，name_type 设为 gcdb_standardized，并通过 inherited_from_series_name_id 指向作为依据的 SeriesName，同时保留相应证据。
- 继承只适用于明确的系列归属；一个 Game 关联多个 Series 时，必须由编辑者确认采用哪个系列作为命名依据，不得自动选择。分支系列应优先使用其自身 SeriesName，不得一律从主系列继承。
- 如果后来发现该 Game 自身存在可靠的官方中文译名，应优先采用单作官方译名；原继承名称如仍有实际使用价值，可保留为中文别名。系列名称发生变化时，不得静默批量覆盖成员 GameName，必须逐项评估并保留修订记录。
- 同一 Game、同一语言/文字体系下，相同 normalized_name 只保留一条名称实体，不因来源性质、地区或证据不同而重复创建；不同地区的使用情况放入 GameNameUsage，多个独立来源放入 SourceAssertion。normalized_name 必须保留文字体系语义，不得通过自动简繁转换把 Hans 与 Hant 名称压成同一去重键。跨脚本转换变体属于搜索派生数据，只用于召回候选。
- 简体中文和繁体中文分别维护标准名称；中文别名均参与站内搜索和详情页名称展示，但默认列表及详情页标题展示标准名称。搜索需保留用户输入原文、命中的名称原文及文字体系，并区分原文精确、同脚本规范化、跨脚本转换和模糊匹配。跨脚本转换不得改变名称身份或作为实体合并依据。

GameNameUsage 单独记录名称的实际使用范围：地区、使用类型、普及程度、使用时期、备注及来源证据。系列名称继承是 GCDB 的命名依据，不应伪装成单作在发行时的官方名称；继承证据应同时能追溯到系列名称及 GameSeries 归属。一个别名可在多个地区使用，不必重复创建名称记录。普及程度可分 widespread、common、limited、uncertain，必须有可追溯证据；不能凭单条来源自动判定为广泛通用。

### Series 与系列名称

Series 表示游戏系列本身，与 Game（单款游戏）是不同实体。系列名称独立存入 SeriesName，字段和名称语义与 GameName 对齐：

- series_id
- language_code、script_code、origin_region_id
- name、normalized_name、name_type、is_preferred
- verification_status，以及来源/证据关联

SeriesNameUsage 记录系列名称在不同地区、社群、媒体和历史时期的实际使用范围，字段语义与 GameNameUsage 对齐。系列标准名称、别名和地区官方名称遵循与 GameName 相同的规则，包括每种中文文字体系最多一个标准名称。同一 Series、同一语言/文字体系下，相同 normalized_name 只保留一条 SeriesName，不因 name_type、地区或证据不同而重复创建；多个来源证据由 SourceAssertion 承接。

GameSeries 负责关联 Game 与 Series，并可记录成员关系类型、系列内排序、备注和证据。系列名称不得复制到每款成员游戏；具体作品独有的译名也不得自动提升为系列名称。相同文字可以分别作为 SeriesName 和 GameName 存在，因为它们指向不同层级的实体。相同中文名称也可以属于不同 Series，不设置全局名称唯一约束。

### 中文默认展示优先级

GCDB 的默认中文展示遵循简体中文优先于繁体中文（Chinese Display Priority）：在未指定繁体显示偏好时，优先使用 Hans 简体中文标准名称；该文字体系没有标准名称时，再使用 Hant 繁体中文标准名称。此规则同时适用于 Game 和 Series 的列表、详情标题及搜索结果默认名称。

该优先级只决定默认选择和排序，不改变 Hans/Hant 各自独立维护标准名称的规则，不删除或降级繁体名称，也不改变名称的官方性质。用户明确选择繁体中文时，应尊重其显示选择。英文、日文等其他语言名称不受此规则影响。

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

DataSource 记录来源名称、地址、条款/许可证、许可状态和署名要求。SourceAssertion 保存字段级来源值、来源记录 ID、URL、版本、获取时间和核验状态，可分别关联 GameName、SeriesName、GameNameUsage、SeriesNameUsage 等名称及使用事实。同一名称实体可以有多个 SourceAssertion；GameName/SeriesName 上的 source_id、evidence_url 仅作为主要来源快捷引用，不限制其证据数量。

来源原始值与 GCDB 当前正式展示值分开保存。多个来源发生冲突时保留各自证据，经过规则校验或人工确认后再确定展示值。

## 10. 社区编辑与历史

EditSuggestion 记录目标对象、字段、当前值、建议值、原因、证据、提交者、状态和处理意见。EditRevision 记录正式修改的前后值、修改者、时间、原因、来源及关联建议。

每次正式修改都保留历史；回滚生成新的反向修订，不删除旧记录。高风险操作包括 Game 合并/拆分、平台归属调整、发行版本拆分/合并、首选名称争议性变更、标准版本变更，以及街机 Set、Parent/Clone、BIOS 依赖和兼容范围重大调整。

多态目标字段需要应用层校验；关键业务关系仍应使用明确外键。关键可编辑实体使用 row_version 或乐观锁处理并发。

## 11. 进一步细化

具体字段类型、外键、唯一约束、索引、状态值、删除/合并策略和实施顺序，以 [DATABASE_SCHEMA.md](DATABASE_SCHEMA.md) 为当前设计基线。该 Schema 仍为草案，需经过真实游戏、发行、普通 ROM 和街机 DAT 样本验证后才能转化为正式 Django Model 和数据库迁移。
