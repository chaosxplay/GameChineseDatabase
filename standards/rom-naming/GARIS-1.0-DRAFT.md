# GCDB Arcade ROM Identification Standard（GARIS）1.0

**状态：草案（Draft）**  
**适用范围：Arcade / MAME / FBNeo 等街机 ROM 生态。**

## 1. 目标

街机 ROM 与普通家用机 ROM 不同。许多街机模拟器、核心和 ROM 管理工具依赖特定版本的 ROM Set 名称、DAT 和父子关系。GCDB 不应把街机 ROM 强行改成普通英文游戏标题文件名。

GARIS 用于统一记录街机游戏身份、模拟器标识、ROM Set、版本和兼容映射。

## 2. 核心原则

1. 模拟器兼容性优先于统一展示文件名。
2. 不自动重命名原始街机 ROM Set。
3. GCDB Game ID 与 MAME/FBNeo 短名称是不同标识。
4. 同一街机游戏可以关联多个 ROM Set、地区版本或修订版本。
5. Parent、Clone、BIOS 依赖和 Set 组织方式必须按对应生态记录。
6. 所有兼容名称必须关联模拟器/核心及 DAT 或 ROM Set 版本。
7. 街机展示名称与实际启动所需的 Set 名称分开保存。

## 3. 应记录的信息

建议为每个街机 ROM Set 映射记录：

- GCDB Game ID。
- GameRelease ID（适用时）。
- Platform ID（Arcade）。
- 标准英文游戏名。
- 模拟器/生态名称（MAME、FBNeo 等）。
- 核心名称及版本（适用时）。
- Short Name / Set Name。
- Parent Set。
- Clone Set 或 Clone 关系。
- BIOS 依赖。
- ROM Set 组织类型（Split、Merged、Non-Merged 等，按生态定义）。
- DAT 名称、版本或校验标识。
- 来源和采集时间。
- 兼容性说明。

## 4. MAME

MAME Short Name 是机器/Set 识别标识，不等于 GCDB Game ID，也不一定等于玩家熟悉的展示名称。

例如 `pacman` 可作为 MAME 机器短名称的示例；实际 Set 文件名和内容必须以目标 MAME 版本的 DAT 为准。

需要维护：
- MAME Short Name。
- Parent/Clone 关系。
- BIOS 依赖。
- ROM Set 版本。
- Split/Merged/Non-Merged 等组织方式。
- 对应 DAT 来源和版本。

## 5. FBNeo 与其他生态

FBNeo、旧版 FinalBurn Alpha、MAME 不应假设共享同一套短名称或 ROM Set。每个生态独立保存标识和版本映射。

旧核心可能要求与特定年代的 ROM Set 匹配。GCDB 应明确记录核心版本或兼容目标，不能只写“支持 MAME”而不说明版本。

## 6. ROM Set 与游戏实体

一个 Game 可以关联多个 Set；一个 Set 也可能包含多个芯片映像及依赖文件。ROM Set 不是简单的一张游戏封面或一个普通 ROM 文件。

Parent/Clone 关系应按机器和 Set 语义保存。地区变体、修订版、不同硬件版本和完全独立作品应区别处理。

## 7. 文件命名策略

GCDB 可以提供街机游戏的规范英文展示名称，但不得将它强制替换为模拟器要求的 Set 名称。

实际 ROM 压缩包或目录名称必须遵循用户选择的模拟器/核心及其对应 DAT。GCDB 应提供映射和兼容提示，而不是擅自重命名。

## 8. 发布前验证

GARIS 正式发布前必须：
- 研究 MAME 与 FBNeo 的实际 DAT 格式。
- 验证不同版本的 Short Name 和 Parent/Clone 关系。
- 验证 BIOS 依赖及 Set 组织方式。
- 区分游戏本体、机器、Set 和 ROM 文件。
- 定义版本标识和映射更新策略。
- 使用真实 ROM Set 样本测试，不发布 ROM 内容本身。
