# GCDB 数据模型（初步设计）

## 1. 设计原则

GCDB 以游戏本体为中心，明确区分：

- **Game：** 抽象的游戏本体。
- **GameName：** 游戏在某种语言、地区和名称类型下的名称。
- **GameRelease：** 游戏在特定平台、地区或发行条件下的发行记录。
- **ROM：** 可识别的具体 ROM 映像或街机 ROM Set 记录。
- **ROMName：** ROM 对应的 GCDB 规范文件名或兼容名称。

文件名可以改变，内部身份 ID 不应随之改变。

## 2. 核心实体

| 实体 | 主要职责 |
|---|---|
| Game | 游戏本体 |
| GameName | 多语言、地区化名称和别名 |
| GameRelease | 平台、地区、发行日期、版本等发行信息 |
| ROM | 具体 ROM 或街机 ROM Set 记录 |
| ROMName | ROM 的规范名称、语言标签和名称版本 |
| Platform | 统一游戏平台 |
| Genre | 游戏类型 |
| Company | 开发商、发行商等组织 |
| Person | 游戏相关人员 |
| GameCredit | 游戏与公司/人员的制作关系 |
| GameMedia | 封面、截图及其他媒体 |
| GameRelation | 游戏之间的关系 |
| ExternalID | 外部数据库标识 |
| DataSource | 数据来源定义 |
| SourceAssertion | 某来源提供的具体字段值及证据 |
| Review | 用户评分和评论 |
| EditSuggestion | 修改建议和纠错 |
| EditRevision | 已发生的修改历史 |
| UserGame | 用户与游戏之间的收藏、状态和记录 |

## 3. 身份关系

```text
Game
 ├── GameName
 ├── GameRelease
 │    ├── Platform
 │    ├── Region
 │    └── ROM
 │         ├── ROMName
 │         ├── Hashes
 │         └── SourceMappings
 ├── GameMedia
 ├── GameRelation
 ├── GameCredit
 ├── ExternalID
 ├── Review
 └── EditRevision
```

一个 Game 可以有多个 GameName 和 GameRelease；一个发行版本可以关联多个 ROM 记录。实际关系应允许特殊平台和多介质发行的差异，不应假设所有游戏都是“一游戏一 ROM”。

## 4. Game ID

每个游戏本体分配稳定、永久的 GCDB ID。

不得将游戏标题、中文名称、ROM 文件名或第三方数据库 ID 直接作为内部主键。外部 ID 应通过 ExternalID 关联。

## 5. GameName

建议字段：
- `game_id`
- `language_code`：采用 BCP 47 风格代码，如 `zh-CN`、`zh-TW`、`en`、`ja`
- `region_id`（可空）
- `name`
- `name_type`：official、regional_official、community、alias、historical、transliteration 等
- `is_preferred`
- `source_id`
- `source_record_id`
- `evidence_url`
- `created_at` / `updated_at`

简体中文和繁体中文应独立维护。民间译名和官方名称不能混为一条记录。

## 6. GameRelease

建议字段：
- `game_id`
- `platform_id`
- `region_id`
- `release_date`
- `edition`
- `version`
- `release_title`
- `catalog_number` / `product_code`（适用时）
- `source_id`

不同平台、地区和具有独立意义的发行版本可以分别建档。移植版、重制版和复刻版不应一律合并到同一 Game；应根据实际作品身份判断，并通过关系实体关联。

## 7. ROM 与 ROMName

ROM 建议保存：
- `game_id`
- `release_id`（可空，待确认时允许为空）
- `platform_id`
- `rom_kind`：cartridge、disc、file_set、arcade_set、other
- `region_id`
- `content_languages`
- `revision`
- `dump_status`
- `original_filename`
- `source_id`
- `created_at`

校验值应采用独立 Hash 记录，算法包括 CRC32、MD5、SHA-1、SHA-256 等；不同算法不可混用，校验值也不应简单拼进普通文件名。

ROMName 建议保存：
- `rom_id`
- `filename`
- `name_kind`：gcdb_standard、source_original、emulator_required、alias
- `naming_standard` 和版本
- `language_code`（仅在该名称本身确有语言属性时使用；GCDB 正式普通 ROM 文件名原则上为英文）
- `source_id`
- `is_preferred`

普通 ROM 的 GCDB 标准文件名使用英文。街机模拟器所需的短名称和 Set 名称应作为兼容标识保存，不应误认为普通展示文件名。

## 8. 游戏关系

建议支持：
- `port_of`
- `remake_of`
- `remaster_of`
- `sequel_to`
- `prequel_to`
- `part_of_series`
- `same_game_as`

关系类型应有方向性和明确语义。实体合并与“同一作品”关系不是同一操作。

## 9. 来源与冲突

同一个字段可以存在多个来源值。GCDB 应保留来源断言和证据，再根据规则或人工确认决定当前展示值。来源权威性不等于绝对正确性。

外部数据导入不得直接覆盖已人工确认资料。导入过程应支持幂等、冲突队列和审计记录。

## 10. 待进一步确定

本文件是初步模型，不是最终数据库迁移定义。正式建表前还需确定：
- ID 格式和生成策略。
- 地区、语言和平台字典。
- ROM 与发行版本的基数和例外。
- 多文件、光盘镜像和街机 Set 的细分模型。
- 来源断言的字段级结构。
- 删除、合并、拆分和历史保留策略。
