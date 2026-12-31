# GCDB 数据模型（初步设计）

## 1. 设计目标

GCDB 的数据模型服务于中文游戏资料整理、规范化、网站检索和社区共同维护。模型以游戏文本资料为中心，不围绕 ROM 文件、刮削匹配或第三方数据分发设计。

核心实体：
- **Game：** 游戏本体。
- **GameName：** 游戏在特定语言、地区和名称类型下的名称。
- **GameRelease：** 游戏在特定平台、地区或发行条件下的发行记录。
- **Platform：** 统一游戏平台。
- **Genre：** 游戏类型。
- **Company：** 开发商、发行商等组织。
- **GameMedia：** 少量封面和游戏截图。
- **DataSource / SourceAssertion：** 资料来源及字段证据。
- **EditSuggestion / EditRevision：** 社区修改建议、纠错和正式修订历史。

## 2. 核心实体职责

| 实体 | 主要职责 |
|---|---|
| Game | 游戏本体、首选显示资料 |
| GameName | 多语言名称、地区名称、别名和历史名称 |
| GameRelease | 平台、地区、发行日期、版本或特别版信息 |
| Platform | 统一游戏平台和平台别名 |
| Genre | 游戏类型 |
| Company | 开发商、发行商等公司 |
| GameCompany | 游戏与公司的关系及角色 |
| Person（按需） | 重要制作人员 |
| GameMedia | 少量封面和游戏截图 |
| GameRelation | 系列、续作、前传、重制版等关系 |
| DataSource | 资料来源定义 |
| SourceAssertion | 字段级来源值和证据 |
| EditSuggestion | 修改建议、纠错和待审核内容 |
| EditRevision | 已发生的正式修改历史 |
| User | 贡献者、审核者和管理员 |

不建立 ROM、ROMName、Hash、ROM Set 或模拟器兼容映射实体。

## 3. 身份关系

```text
Game
 ├── GameName
 ├── GameRelease
 │    ├── Platform
 │    └── Region
 ├── GameCompany
 │    └── Company
 ├── GameMedia
 ├── GameRelation
 ├── SourceAssertion
 ├── EditSuggestion
 └── EditRevision
```

一个 Game 可以有多个名称和多个发行版本。一个游戏在不同平台或地区的发行信息可以分别记录，但不应仅因平台不同就自动创建不同的游戏本体。

## 4. Game ID

每个游戏本体分配稳定、永久的 GCDB ID。

不得将游戏标题、中文名称或第三方数据库 ID 直接作为内部主键。外部 ID（如果确有必要用于内部核对）应作为来源映射信息保存，不作为 GCDB 主键，也不构成对外数据服务承诺。

## 5. GameName

建议字段：
- `game_id`
- `language_code`：采用 BCP 47 风格代码，如 `zh-CN`、`zh-TW`、`en`、`ja`
- `region_id`（可空）
- `name`
- `normalized_name`
- `name_type`：official、regional_official、community、alias、historical、transliteration、fan_translation 等
- `is_preferred`
- `source_id`（可空）
- `evidence_url`（可空）
- `verification_status`
- `created_at` / `updated_at`

简体中文和繁体中文应独立维护。民间译名和官方名称不能混为一条记录。每种语言可有首选显示名称，但其他有效名称仍应保留用于搜索。

## 6. Game

建议字段：
- `id`
- `preferred_name_zh_cn`（可由 GameName 关系计算，不一定冗余存储）
- `short_description`
- `description`
- `first_release_year`（允许未知）
- `status`：draft、published、needs_review、archived
- `created_at` / `updated_at`

名称应以 GameName 为权威记录，避免在 Game 表中重复维护多个相互冲突的名称字段。

## 7. GameRelease

建议字段：
- `game_id`
- `platform_id`
- `region_id`
- `release_date`（可空）
- `release_year`（日期不完整时可用）
- `edition`（可空）
- `version`（可空）
- `release_title`（可空）
- `catalog_number` 或 `product_code`（确有资料价值时使用）
- `source_id`（可空）

不同平台、地区和具有独立意义的发行版本可以分别建档。移植版、重制版和复刻版不应一律合并或拆分，应根据作品身份和资料语义判断，并通过 GameRelation 关联。

## 8. Platform、Genre 与 Company

平台、类型和公司应使用独立字典及稳定 ID。平台别名用于搜索和资料整理，不应造成重复平台记录。

GameCompany 应明确公司角色，例如 developer、publisher 或其他制作关系。同一家公司可以在不同游戏中承担不同角色。

## 9. GameMedia

首期只支持少量封面和游戏截图。建议字段：
- `game_id` 或 `release_id`
- `media_type`：cover、screenshot
- `storage_key`
- `source_name`
- `source_url`
- `rights_status`
- `credit`（可空）
- `created_at`

图片仅用于网站辅助展示。应保留来源和授权信息，支持隐藏、替换及版权投诉后的下架处理。

## 10. 来源与冲突

同一个字段可能存在多个来源值。GCDB 应保留来源断言和证据，再根据来源可靠性、资料时效和人工确认决定当前展示值。

建议 SourceAssertion 保存：
- 对象类型和对象 ID。
- 字段名称。
- 来源原始值。
- 来源名称及记录标识（如适用）。
- 来源 URL 或证据说明。
- 获取时间。
- 核验状态。

外部参考资料不得直接覆盖已人工确认的资料。来源记录用于内部追溯，不意味着可以公开复制来源数据库。

## 11. 社区编辑与历史

EditSuggestion 应记录目标对象、字段、当前值、建议值、原因、证据、提交者、状态和处理意见。

EditRevision 应记录对象、字段、修改前后值、修改者、修改时间、原因、来源及关联建议/审核记录。

并发编辑使用版本号或乐观锁。游戏合并、拆分和平台归属调整等高风险操作应记录完整关系变化，并提供可审计的恢复方案。

## 12. 待进一步确定

正式建表前还需确定：
- Game ID 格式和生成策略。
- 语言、地区、平台和类型字典。
- Game 与 GameRelease 的边界及特殊发行案例。
- GameName 首选名称和同语言多地区优先级。
- GameRelation 关系类型。
- 来源断言的字段级结构。
- 社区字段权限、审核策略和历史保留规则。
- 图片授权状态和下架流程。
