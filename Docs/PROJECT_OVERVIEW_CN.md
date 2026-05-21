# GemHunterMatch 项目说明（玩法与技术架构）

## 1. 项目定位

GemHunterMatch 是一个基于 Unity 的关卡制三消游戏样例项目，核心特性包括：

- 目标收集 + 步数限制的经典三消循环
- 形状匹配触发特殊宝石（火箭、炸弹、同色清除）
- 障碍物系统（可锁格、可受击木箱）
- 关卡编辑工作流（Tilemap Authoring -> 运行时棋盘数据）
- UI Toolkit 界面、VFX Graph 特效池、AudioMixer 音量分组

## 2. 玩法说明

### 2.1 单局目标与胜负

- 每关由 `LevelData` 定义：关卡名、最大步数、低步数阈值、目标宝石类型及数量。
- 玩家每次成功交换并产生有效结果后消耗 1 步。
- 胜利条件：所有目标计数归零。
- 失败条件：剩余步数降至 0 且棋盘结算完成后结束。

### 2.2 玩家交互

- 输入来源：Unity Input System（点击/触摸 + 屏幕坐标）。
- 核心操作：在棋盘上滑动，将可移动相邻宝石交换。
- 非法交换：若交换后不形成匹配，也未触发可用宝石效果，则回退交换。
- 双击触发：可用类宝石（`Usable=true`，例如部分特殊宝石）可通过双击触发。
- 道具模式：底部栏选中道具后，点击目标格子释放效果。

### 2.3 匹配与连锁规则

项目匹配不是仅“直线三连”检测，而是两层机制：

- 连通域收集：先找同类型连通宝石集合。
- 规则判定：
  - 线性匹配：从候选点提取长度 >= 3 的横/竖线。
  - 形状匹配：将连通域与 `BonusGem` 的 `MatchShape` 比较（支持旋转/镜像）。

匹配结果处理：

- 进入 `MatchTicking` 阶段，播放消除动画与特效。
- 计入目标统计（`LevelData.Matched`），触发 UI 飞行反馈。
- 生成空位，触发重力下落、斜向下落与刷新生成（Spawner）。
- 若匹配达到形状条件，可在原点生成对应特殊宝石。

### 2.4 特殊宝石（Bonus Gem）

- LineRocket：沿水平或竖直方向推进，清理整行/整列内容。
- SmallBomb：清理上下左右十字范围。
- LargeBomb：清理 5x5 区域。
- ColorClean：选择目标颜色并清除全盘该类型宝石。

统一特性：

- 继承 `BonusGem`，通过 `Use(...)` 触发效果。
- 可与普通消除链路协作，且支持和障碍物交互。

### 2.5 障碍与阻挡

- Obstacle：基础障碍抽象类，支持多阶段状态、受击切换、状态特效。
- TieBlocker：锁定格子，格子参与匹配事件后逐步解锁。
- Crate：不可移动宝石，支持血量与受击阶段；可由邻接消除触发损伤。

### 2.6 经济与局外系统（样例性质）

- 消除收益：单次匹配删除数量达到一定规模时可加金币。
- 商店系统：
  - 购买金币
  - 购买生命
  - 购买战内道具（Bonus Item）
- 备注：代码注释已标明部分经济行为用于演示用途。

## 3. 技术架构

### 3.1 总体分层

```mermaid
flowchart TD
    A[Init Scene] --> B[GameManager 单例常驻]
    B --> C[Main Menu]
    C --> D[Level Scene]

    D --> E[LevelData 关卡规则]
    D --> F[Board 棋盘核心循环]
    D --> G[UIHandler 界面与动画]

    F --> H[Gem / BonusGem / Obstacle]
    F --> I[BoardCell 数据模型]
    F --> J[Match 匹配对象]

    B --> K[GameSettings 配置聚合]
    B --> L[VFXPoolSystem]
    B --> M[Audio Sources + Mixer]
```

### 3.2 启动与场景流

- `InitLoader` 在初始场景中切到主菜单场景。
- `GameManager` 使用常驻单例（`DontDestroyOnLoad`）：
  - Editor 下可从任意场景自动实例化。
  - 负责输入、音频、全局资源、UI 顶层状态切换。
- `MainMenu` 根据 `LevelList` 动态生成关卡按钮并加载关卡。

### 3.3 关卡数据驱动

- `LevelData` 是关卡内的规则入口：
  - 步数管理
  - 目标管理
  - 胜负事件派发
  - 屏幕变化时相机重算触发
- `LevelList` 在 Editor 构建前检查场景列表并同步 Build Settings。

### 3.4 棋盘内核（Board）

`Board` 是最核心系统，负责：

- 网格数据：`Dictionary<Vector3Int, BoardCell>`
- 输入解释：按下/释放、滑动方向、双击触发
- 交换状态机：`SwapStage.Forward/Return`
- 匹配检测：`DoCheck`（连通域 + 线匹配 + 形状匹配）
- 消除结算：`MatchTicking`
- 重力求解：垂直下落、斜向下落、Spawner 补充
- 可行步提示：`FindAllPossibleMatch` + Hint 指示器
- 扩展动作：`IBoardAction`（例如火箭推进）

运行时主循环（简化）：

1. 处理输入与交换
2. 处理下落/弹跳
3. 处理匹配检测
4. 处理匹配删除
5. 处理空格填充
6. 若稳定则刷新可行步、可能触发结算界面

### 3.5 表现层

- UI：Unity UI Toolkit（`UIDocument` + UXML + USS）
  - 主界面、结算、设置、商店、道具栏、调试菜单
  - 宝石/金币飞行到 UI 的过渡动画
- VFX：Visual Effect Graph + `VFXPoolSystem`
  - 预实例化与轮询回收，避免频繁创建销毁
- 音频：双音乐源淡入淡出 + SFX 源队列复用 + AudioMixer 三段音量

### 3.6 编辑器与关卡制作工作流

项目采用 Tilemap 作为“编辑期语义层”，运行时转为内存棋盘结构：

- `GemPlacerTile`：定义可放置格和初始宝石。
- `GemSpawner`：定义刷新生成点。
- `ObstaclePlacer`：定义障碍放置。

对应文档 `NewLevel.md` 说明了新关卡模板和逻辑层/背景层分离方式。

## 4. 关键数据结构

- `GameSettings`：视觉、音频、商店、特殊宝石配置总入口。
- `BoardCell`：单格运行态（当前宝石、入场宝石、障碍、锁定态）。
- `Gem`：可移动/可消除基础对象。
- `BonusGem`：特殊宝石基类，支持形状定义与效果触发。
- `Match`：一次消除事务（来源、是否强制删除、生成奖励等）。

## 5. 当前项目特征与风险点

### 5.1 已具备特征

- 完整可玩的三消核心闭环（输入、匹配、连锁、结算）。
- 数据驱动的关卡目标与步数逻辑。
- 相对清晰的系统边界（关卡、棋盘、表现、局外）。

### 5.2 可优化点

- `FindAllPossibleMatch` 全盘扫描可在大地图上优化为增量检测。
- `Board` 逻辑体量较大，可拆分输入、匹配、重力子模块提升可维护性。
- 经济系统目前偏演示，可加入更完整的资源闭环与持久化。
- 自动化测试尚未见完整覆盖，可增加棋盘规则单元测试与回归测试。

## 6. 目录级理解（核心）

- `Assets/GemHunterMatch/Scripts`：核心逻辑（棋盘、关卡、UI、道具、障碍）。
- `Assets/GemHunterMatch/UI`：UXML/USS 界面定义。
- `Assets/GemHunterMatch/Scenes`：`Init`、`Main`、`Level1~3`。
- `Assets/GemHunterMatch/Data`：如 `LevelList.asset`。
- `Assets/GemHunterMatch/Documentation`：项目文档与关卡说明。

## 7. 版本与技术栈

- Unity 版本：6000.2.3f1
- 关键包：
  - Input System
  - Universal RP (URP)
  - Visual Effect Graph
  - UI Toolkit / UIElements
  - 2D Tilemap 相关包

---

另见开发者上手指南：[DEVELOPER_ONBOARDING_CN.md](DEVELOPER_ONBOARDING_CN.md)。
