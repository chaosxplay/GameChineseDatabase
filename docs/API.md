# GCDB 开放 API 与数据快照

## 1. 目标

开放 API 和结构化数据快照是 GCDB 的核心能力。GMM 等软件通过公开接口获取数据，不直接访问 GCDB 数据库。

## 2. API 原则

- 使用版本化路径，例如 `/api/v1/`。
- 提供 OpenAPI 文档。
- 支持分页、排序、筛选和字段扩展。
- 对稳定 ID、错误格式和兼容性作出明确承诺。
- 区分公开资料、用户隐私数据和受来源许可限制的数据。
- 对写入类贡献接口实施认证、限流和审计。

## 3. 初步端点

### 游戏和资料
```http
GET /api/v1/games
GET /api/v1/games/{id}
GET /api/v1/games/{id}/names
GET /api/v1/games/{id}/releases
GET /api/v1/games/{id}/reviews
GET /api/v1/platforms
GET /api/v1/companies
GET /api/v1/search
```

### ROM 与标准
```http
GET /api/v1/roms
GET /api/v1/roms/{id}
GET /api/v1/roms/{id}/names
GET /api/v1/roms/lookup
GET /api/v1/standards
GET /api/v1/standards/rom-naming
GET /api/v1/mappings
```

### 贡献与变更
```http
POST /api/v1/contributions
GET /api/v1/changes
```

以上是初步资源设计，正式端点、参数和响应结构应在 API Schema 中定义。

## 4. 搜索与 ROM 匹配

搜索支持多语言标准名称、别名、历史名称、外部 ID 和厂商信息。

ROM 查询可结合：
- Platform ID。
- 文件名及其规范化结果。
- ROM 校验值。
- 地区和实际语言。
- Release ID。
- 外部数据源映射。

模糊匹配只能返回候选，不能仅凭相似文件名自动认定 ROM 身份。

## 5. 数据快照

建议使用 JSONL 压缩文件，按版本发布：

```text
releases/
└── latest/
    ├── manifest.json
    ├── games.jsonl.gz
    ├── names.jsonl.gz
    ├── releases.jsonl.gz
    ├── roms.jsonl.gz
    ├── platforms.json
    ├── sources.json
    └── mappings.jsonl.gz
```

manifest 至少记录：
- 数据版本。
- 生成时间。
- Schema 版本。
- 文件列表及校验值。
- 数据授权和使用说明。
- 增量更新基准（适用时）。

## 6. 快照内容边界

用户评论、私人收藏、个人游戏状态和其他隐私数据不进入公共基础资料快照。

第三方来源数据只有在许可允许的情况下才能公开再分发。不能再分发的数据应从快照中排除，或仅按许可允许的方式提供引用信息。

## 7. 增量更新

后续提供按变更时间或版本号获取增量的机制。客户端应能识别：
- 新增记录。
- 更新记录。
- 合并或废弃记录。
- 规范版本变化。
- 需要重新处理的映射。

## 8. GMM 集成

GMM 可通过 API 或快照获取 Game ID、名称、平台、发行版本、ROM 标识和命名映射。GMM 发现缺失或错误资料时，通过贡献 API 或纠错流程反馈，不直接写入 GCDB 数据库。
