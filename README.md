# 游戏中文数据库（GCDB）

**Game Chinese Database（GCDB）** 是一个以中文游戏资料整理、规范化和网站检索为核心的社区协作项目。资料以文本为主，辅以少量封面和游戏截图；同时保留普通 ROM 文件命名规范、街机 ROM 识别规范及模拟器兼容映射资料。

GCDB 的资料仅用于本项目网站自身的检索查询，不对外开放数据库，不提供公共 API、数据快照、批量数据下载或第三方软件数据服务，也不提供游戏资料刮削功能（包括 GMM）。ROM 命名和兼容映射属于站内规范化资料，不代表托管或分发 ROM 文件，也不提供模拟器运行服务。

## 核心目标

1. 建立以游戏本体为中心的规范化资料库。
2. 维护简体中文、繁体中文、英文、日文等多语言名称及别名。
3. 整理游戏简介、平台、发行年份、开发商、发行商和类型等文本信息。
4. 以少量封面和游戏截图辅助识别。
5. 保留普通 ROM 英文命名规范（GRNS）、街机 ROM 识别规范（GARIS）及模拟器兼容映射。
6. 通过社区编辑、纠错、审核、修改历史和回滚持续改善资料质量。

## 核心原则

- 游戏本体优先，合理区分发行版本。
- 多语言名称按语言、地区和名称类型分别维护。
- 普通 ROM 规范文件名采用英文；街机 ROM 优先尊重 ROM Set、模拟器/核心及 DAT 兼容要求。
- No-Intro、Redump、MAME、FBNeo 等作为外部参考和映射来源，不作为 GCDB 内部主键或唯一标准。
- 保留来源、证据、编辑者和变更历史。
- 社区编辑与纠错是核心功能。
- 遵守第三方资料和图片的来源条款、版权及许可。

## 文档导航

### 项目与技术
- [项目定位与产品规划](docs/PRODUCT.md)
- [系统架构](docs/ARCHITECTURE.md)
- [数据模型](docs/DATA_MODEL.md)
- [PostgreSQL 数据库结构（草案）](docs/DATABASE_SCHEMA.md)
- [数据来源](docs/DATA_SOURCES.md)
- [数据授权](docs/DATA_LICENSES.md)
- [社区贡献规则](docs/CONTRIBUTION_RULES.md)
- [网站内部接口边界](docs/API.md)
- [开发路线图](docs/ROADMAP.md)

### 名称与识别规范
- [多语言游戏名称规范](standards/game-naming/README.md)
- [GRNS 普通 ROM 英文命名规范（草案）](standards/rom-naming/GRNS-1.0-DRAFT.md)
- [GARIS 街机 ROM 识别规范（草案）](standards/rom-naming/GARIS-1.0-DRAFT.md)
- [模拟器兼容映射规范](standards/compatibility/README.md)

## 当前建设重点

优先确定游戏、名称、发行版本、平台、ROM 识别资料、兼容映射、厂商、来源和社区修订的数据结构，再建设网站搜索、详情展示及社区编辑纠错流程。不建设 ROM 下载、游戏资料刮削、第三方 API 或数据快照。
