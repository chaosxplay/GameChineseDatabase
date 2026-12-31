# GCDB 数据模型（初步设计）

## 1. 设计目标

数据模型服务于中文游戏资料整理、规范化、网站检索和社区共同维护。模型以游戏文本资料为中心，并保留 ROM 命名识别和模拟器兼容映射所需的元数据；不围绕 ROM 文件托管、刮削匹配或第三方数据分发设计。

核心实体：Game、GameName、GameRelease、Platform、Genre、Company、ROMRecord、ROMName、ROMHash（按需）、CompatibilityMapping、GameMedia、DataSource、SourceAssertion、EditSuggestion、EditRevision。

## 2. 核心实体职责

| 实体 | 主要职责 |
|---|---|
| Game | 游戏本体 |
| GameName | 多语言名称、别名和历史名称 |
| GameRelease | 平台、地区、发行日期、版本信息 |
| Platform / Genre | 平台和类型字典 |
| Company / GameCompany | 公司及其开发、发行关系 |
| ROMRecord | ROM 识别元数据，不保存 ROM 文件 |
| ROMName | 原始名称、GRNS 规范名、来源名称、街机 Set 短名称 |
| ROMHash（按需） | CRC32、MD5、SHA-1、SHA-256 等识别校验值 |
| CompatibilityMapping | 模拟器/核心版本、DAT、ROM Set、Parent/Clone 和 BIOS 依赖映射 |
| GameMedia | 少量封面和游戏截图 |
| DataSource / SourceAssertion | 资料来源和字段级证据 |
| EditSuggestion / EditRevision | 社区修改建议、纠错和正式修订历史 |

## 3. 身份关系

一个 Game 可以有多个名称和发行版本。一个发行版本可以关联零个或多个 ROM 识别记录。一个 ROM 记录可以有多个名称、校验值和兼容映射。不同平台或地区的发行信息分别记录，但不因平台不同就自动创建不同游戏本体。

## 4. Game 与 GameName

Game 使用稳定、永久的内部 ID，不使用标题或第三方 ID 作为主键。

GameName 建议字段：game_id、language_code（如 zh-CN、zh-TW、en、ja）、region_id、name、normalized_name、name_type、is_preferred、source_id、evidence_url、verification_status、created_at、updated_at。

名称类型至少区分 official、regional_official、community、alias、historical、transliteration、fan_translation。简体中文和繁体中文独立维护。

## 5. GameRelease

建议字段：game_id、platform_id、region_id、release_date、release_year、edition、version、release_title、catalog_number/product_code、source_id。

移植版、重制版和复刻版应根据作品身份和资料语义判断是否独立建档，并通过游戏关系关联。

## 6. ROMRecord、ROMName 与 ROMHash

ROMRecord 是识别资料，不是文件存储对象。建议字段：id、game_release_id、platform_id、rom_kind（general、disc、arcade_set、bios 等）、region_id、revision、standard_id（GRNS、GARIS 等）、standard_version、verification_status、source_id。

ROMName 建议字段：rom_record_id、name、name_type（original、gcdb_standard、no_intro、redump、mame_set、fbneo_set、alias）、language_code、is_preferred、source_id、evidence_url。

普通 ROM 的 GCDB 规范名称遵循 GRNS，使用英文且与界面语言无关。街机 ROM 按 GARIS 识别，保留模拟器/核心要求的 Set 短名称，不强制套用普通 ROM 命名规则。

ROMHash（按需）保存 CRC32、MD5、SHA-1、SHA-256 等校验值及来源、适用文件范围和核验状态。Hash 不放入普通文件名，也不作为游戏本体 ID。

## 7. CompatibilityMapping

建议字段：rom_record_id（可空）、platform_id、emulator_name、core_name、emulator_version/core_version、dat_name、dat_version、dat_source、set_name、parent_set_name、clone_of、bios_dependencies（结构化关联）、compatibility_status、notes、source_id。

映射必须限定适用的模拟器/核心及版本或 DAT 来源。MAME 与 FBNeo 的 Set 名称、依赖和版本可能不同，不能把一个来源的映射视为所有模拟器通用。

## 8. GameMedia

首期只支持少量封面和游戏截图。建议字段：game_id 或 release_id、media_type（cover、screenshot）、storage_key、source_name、source_url、rights_status、credit、created_at。保留来源和授权信息，支持隐藏、替换及版权投诉下架。

## 9. 来源与冲突

同一字段可能存在多个来源值。保留来源断言和证据，再根据可靠性、时效和人工确认决定展示值。No-Intro、Redump、MAME、FBNeo 等仅作为名称、校验或兼容关系参考来源，不作为内部主键或唯一规范。

## 10. 社区编辑与历史

EditSuggestion 记录目标对象、字段、当前值、建议值、原因、证据、提交者、状态和处理意见。EditRevision 记录对象、字段、修改前后值、修改者、时间、原因、来源及关联建议/审核记录。

ROM 规范名称、Hash、Set 映射和 BIOS 依赖的修改同样纳入贡献审核和历史。并发编辑采用版本号或乐观锁。

## 11. 待进一步确定

- Game、GameRelease、ROMRecord ID 格式。
- 语言、地区、平台和类型字典。
- Game 与 GameRelease 的边界及特殊发行案例。
- GRNS/GARIS 字段定义和版本管理。
- 普通 ROM、光盘、多文件游戏和街机 Set 的记录粒度。
- Hash 的采集、核验和授权边界。
- 模拟器/核心、DAT、Parent/Clone 和 BIOS 依赖结构。
- 社区字段权限、审核策略和历史保留规则。
