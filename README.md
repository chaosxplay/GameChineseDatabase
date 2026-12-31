# 游戏中文数据库（GCDB）

**Game Chinese Database** 是一个面向中文用户、由社区共同维护的开放游戏资料数据库，同时致力于建立多语言游戏名称规范、独立的英文 ROM 命名规范，以及街机 ROM 识别规范。

- **项目名称：** 游戏中文数据库（Game Chinese Database）
- **简称：** GCDB
- **仓库：** [chaosxplay/GameChineseDatabase](https://github.com/chaosxplay/GameChineseDatabase)

## 项目目标

GCDB 不只是游戏资料查询网站或中英文名称对照表，而是一个由公共网站、规范化数据库、社区协作机制和开放数据服务组成的项目。

核心目标：

1. 建立以游戏本体为中心的游戏资料库，区分游戏、发行版本和具体 ROM。
2. 建立支持语言与地区差异的游戏名称体系，初期重点支持简体中文、繁体中文、英文和日文。
3. 独立制定英文普通 ROM 文件命名规范（GRNS），不直接照搬 No-Intro 或 Redump。
4. 为街机建立独立 ROM 识别规范（GARIS），尊重 MAME、FBNeo 等模拟器及 ROM Set 的兼容要求。
5. 通过社区编辑、纠错、审核和历史记录共同维护资料。
6. 提供开放 API 和数据快照，供 GMM 等软件使用。

## 核心原则

- 游戏本体优先；ROM 文件或单个平台版本不是游戏本体的唯一身份。
- 游戏名称支持多语言、多地区，不以自动翻译或繁简转换替代正式名称维护。
- 普通 ROM 的 GCDB 规范文件名统一使用英文，不随界面语言变化。
- 街机 ROM 不强制改名，模拟器所需的 ROM Set 名称和版本兼容性优先。
- Game、GameRelease、ROM 使用独立标识。
- 外部资料先暂存、标准化、匹配和校验，不直接覆盖人工确认数据。
- 保留来源、授权、变更历史和可回滚记录。
- 代码许可与数据许可分别管理。

## 文档导航

### 项目与技术设计
- [项目定位与产品规划](docs/PRODUCT.md)
- [系统架构](docs/ARCHITECTURE.md)
- [数据模型](docs/DATA_MODEL.md)
- [数据来源与导入策略](docs/DATA_SOURCES.md)
- [数据授权原则](docs/DATA_LICENSES.md)
- [社区贡献与治理规则](docs/CONTRIBUTION_RULES.md)
- [开放 API 与数据快照](docs/API.md)
- [开发路线图](docs/ROADMAP.md)

### 命名标准
- [多语言游戏名称规范](standards/game-naming/README.md)
- [GRNS：通用英文 ROM 命名规范（草案）](standards/rom-naming/GRNS-1.0-DRAFT.md)
- [GARIS：街机 ROM 识别规范（草案）](standards/rom-naming/GARIS-1.0-DRAFT.md)
- [外部标准兼容映射](standards/compatibility/README.md)

## 标准状态说明

当前文档记录项目方向和初步设计。GRNS、GARIS 的字段、格式和示例均为**草案**，尚未作为正式稳定标准发布。正式版本应经过真实 ROM 样本验证、兼容性测试和公开评审，并采用版本号管理。

## 与 GMM 的关系

GMM（Game Metadata Manager）是 GCDB 的重要数据使用方。GCDB 负责游戏身份、名称、发行版本、ROM 命名与映射数据；GMM 负责本地游戏资料刮削、媒体管理和资料生成。双方通过公开 API 或数据快照协作，不直接共享数据库。

## 初期开发重点

优先完成阶段 0：数据模型、名称数据结构、GRNS/GARIS 草案、数据来源与授权规则、导入流程和测试基础。完成这些基础设计后，再大规模导入数据并开发公共网站。

更多内容请阅读[项目总体规划](docs/PRODUCT.md)和[开发路线图](docs/ROADMAP.md)。
