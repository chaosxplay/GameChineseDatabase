# GCDB 开发路线图

路线图以先建立稳定数据标准、再扩大数据量和网站功能为原则。各阶段可迭代推进，不以覆盖率数字替代实际质量。

## 阶段 0：项目基础与标准制定

目标：确定可执行的数据规范和命名标准，避免大量导入后再返工。

- 建立 GitHub 仓库和项目文档。
- 确定 Game、GameName、GameRelease、ROM、ROMName 等数据模型。
- 确定 Game ID、Release ID、ROM ID 及平台标识策略。
- 制定多语言游戏名称数据结构。
- 研究 No-Intro、Redump、MAME 的数据与兼容方式。
- 制定 GRNS 英文普通 ROM 命名草案。
- 制定 GARIS 街机 ROM 识别草案。
- 确定来源、授权、贡献和历史记录机制。
- 建立 Schema、迁移、CI 和有价值的测试基础。

阶段成果：数据模型草案、命名标准草案、兼容映射方案、授权清单和可运行的项目骨架。

## 阶段 1：初始数据建设

- 导入 RomNameCN 现有 70 个 CSV。
- 评估并导入 GameTDB 等适合使用的数据。
- 整理 MAME 辅助数据。
- 建立统一 Platform ID 和外部平台映射。
- 建立名称标准化、实体匹配和冲突检测。
- 建立候选名称审核流程。
- 建立 ROM 校验信息和外部命名映射。

## 阶段 2：公共资料网站

- 首页和全局搜索。
- 游戏列表、详情和平台分类。
- 多语言名称及发行版本展示。
- 厂商、类型、系列和关联游戏。
- 游戏媒体。
- 管理后台。
- SEO 和响应式布局。

## 阶段 3：社区协作

- 注册登录和用户权限。
- 修改建议、直接编辑和纠错。
- 编辑历史、差异对比和回滚。
- 审核、举报和申诉。
- 评分、评论和回复。
- 收藏、游玩状态、自建列表。
- 个人主页和排行榜。

## 阶段 4：开放数据生态

- 稳定版 API 和 OpenAPI 文档。
- 数据快照、manifest 和增量更新。
- GMM 集成。
- 更多数据来源和平台。
- GRNS/GARIS 规范迭代及兼容映射。
- 自动数据质量检查。

## 首批平台优先级

### 第一批
FC/NES、SFC/SNES、GB、GBC、GBA、Mega Drive/Genesis、Master System、Game Gear、PlayStation、PlayStation 2、PSP。

### 第二批
NDS、3DS、Wii、Wii U、Switch、Xbox、Xbox 360、Arcade/MAME。

### 第三批
PC、DOS、Windows、macOS、Linux 和其他平台。

## 首期明确不做

ActivityPub、私信、实时聊天、攻略 Wiki、ROM 下载、模拟器、商城、复杂推荐算法和原生手机 App。
