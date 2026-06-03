# GemHunterMatch

一个基于 Unity 的关卡制三消游戏样例项目，展示了完整的三消核心循环、关卡数据驱动、特殊宝石系统、障碍物系统以及基于 Tilemap 的关卡编辑工作流。

---

## 目录

- [项目概述](#项目概述)
- [核心特性](#核心特性)
- [技术栈](#技术栈)
- [项目结构](#项目结构)
- [快速开始](#快速开始)
- [玩法说明](#玩法说明)
- [系统架构](#系统架构)
- [关卡制作](#关卡制作)
- [二次开发指南](#二次开发指南)
- [文档](#文档)

---

## 项目概述

GemHunterMatch 是一个功能完整的三消游戏原型，采用经典的目标收集 + 步数限制玩法循环。项目设计目标是为开发者提供一个清晰、可扩展的三消游戏基础框架，涵盖从核心玩法到关卡编辑、UI、特效、音频的完整链路。

---

## 核心特性

| 特性 | 说明 |
|------|------|
| **经典三消玩法** | 滑动交换相邻宝石，形成3个及以上同色连线进行消除 |
| **目标驱动关卡** | 每关设定特定收集目标和最大步数限制 |
| **特殊宝石系统** | 支持形状匹配生成火箭、炸弹、同色清除等特殊宝石 |
| **障碍物系统** | 包含锁定格（TieBlocker）和可破坏木箱（Crate） |
| **连锁反应** | 消除后触发重力下落、斜向滑落、新生成补充的完整连锁 |
| **关卡编辑工作流** | 基于 Tilemap 的可视化关卡编辑，运行时转为内存棋盘数据 |
| **完整表现层** | UI Toolkit 界面、VFX Graph 特效池、AudioMixer 音量分组 |
| **局外系统** | 金币、生命、商店、战内道具（样例性质） |

### 特殊宝石类型

- **LineRocket**：沿水平或竖直方向推进，清理整行/整列
- **SmallBomb**：清理十字范围（上下左右）
- **LargeBomb**：清理 5×5 区域
- **ColorClean**：选择目标颜色并清除全盘该类型宝石

---

## 技术栈

- **引擎**：Unity 6000.2.3f1
- **渲染管线**：Universal Render Pipeline (URP) 2D
- **输入系统**：Unity Input System
- **UI 系统**：UI Toolkit (UXML + USS)
- **特效系统**：Visual Effect Graph
- **关卡编辑**：2D Tilemap
- **音频系统**：AudioMixer + 双音乐源交叉淡入淡出

---

## 项目结构

```
GemHunterMatch/
├── Assets/
│   ├── GemHunterMatch/              # 游戏核心资源
│   │   ├── Scripts/                 # 核心逻辑脚本
│   │   │   ├── Board.cs             # 棋盘核心循环
│   │   │   ├── BoardCell.cs         # 单格数据模型
│   │   │   ├── GameManager.cs       # 全局管理器（单例常驻）
│   │   │   ├── LevelData.cs         # 关卡规则与目标
│   │   │   ├── Gem.cs               # 宝石基类
│   │   │   ├── Match.cs             # 匹配事务对象
│   │   │   ├── BonusGem/            # 特殊宝石实现
│   │   │   ├── BonusItem/           # 战内道具
│   │   │   ├── UI/                  # UI 逻辑
│   │   │   └── Editor/              # 编辑器扩展
│   │   ├── Scenes/                  # 场景文件
│   │   │   ├── Init.unity           # 初始化场景
│   │   │   ├── Main.unity           # 主菜单场景
│   │   │   └── Level1~3.unity       # 关卡场景
│   │   ├── UI/                      # UXML/USS 界面定义
│   │   ├── Prefabs/                 # 游戏对象预制体
│   │   ├── Data/                    # 配置数据（LevelList.asset 等）
│   │   ├── Tiles/                   # Tilemap 图块定义
│   │   ├── ShaderGraphs/            # Shader Graph 材质
│   │   ├── VFX/                     # Visual Effect Graph 特效
│   │   ├── Audio/                   # 音频资源与 Mixer
│   │   ├── Images/                  # 图片资源
│   │   ├── Fonts/                   # 字体资源
│   │   └── Documentation/           # 项目文档
│   └── Settings/                    # URP 渲染管线配置
├── Docs/                            # 开发文档
│   ├── PROJECT_OVERVIEW_CN.md       # 项目总览
│   └── DEVELOPER_ONBOARDING_CN.md   # 开发者上手指南
└── GemHunterMatch.slnx              # 解决方案文件
```

---

## 快速开始

### 环境要求

- Unity Editor 6000.2.3f1
- Unity Hub

### 运行项目

1. 使用 Unity Hub 打开项目根目录
2. 等待 Package 导入完成，确认 Console 无阻断性报错
3. 打开场景 `Assets/GemHunterMatch/Scenes/Init.unity`
4. 点击 Play，游戏会通过 `InitLoader` 自动进入主菜单
5. 在主菜单选择任意关卡（Level1/2/3）进入战斗

> **提示**：在 Editor 下可直接从任意关卡场景启动，`GameManager` 会自动按需实例化，便于局部调试。

---

## 玩法说明

### 单局目标与胜负

- 每关由 `LevelData` 定义：关卡名、最大步数、目标宝石类型及数量
- 玩家每次成功交换并产生有效结果后消耗 1 步
- **胜利条件**：所有目标计数归零
- **失败条件**：剩余步数降至 0 且棋盘结算完成后结束

### 玩家交互

- **滑动交换**：在棋盘上滑动，将可移动相邻宝石交换
- **非法交换**：若交换后不形成匹配，也未触发可用宝石效果，则回退交换
- **双击触发**：可用类宝石（`Usable=true`）可通过双击触发效果
- **道具模式**：底部栏选中道具后，点击目标格子释放效果

### 匹配规则

项目匹配不是仅"直线三连"检测，而是两层机制：

1. **连通域收集**：先找同类型连通宝石集合
2. **规则判定**：
   - **线性匹配**：从候选点提取长度 ≥ 3 的横/竖线
   - **形状匹配**：将连通域与 `BonusGem` 的 `MatchShape` 比较（支持旋转/镜像）

---

## 系统架构

### 启动与场景流

```
Init Scene → GameManager 单例常驻 → Main Menu → Level Scene
```

- `InitLoader`：在初始场景中切到主菜单场景
- `GameManager`：使用常驻单例（`DontDestroyOnLoad`），负责输入、音频、全局资源、UI 顶层状态切换
- `MainMenu`：根据 `LevelList` 动态生成关卡按钮并加载关卡

### 棋盘内核（Board）

`Board` 是最核心系统，负责：

- 网格数据：`Dictionary<Vector3Int, BoardCell>`
- 输入解释：按下/释放、滑动方向、双击触发
- 交换状态机：`SwapStage.Forward/Return`
- 匹配检测：`DoCheck`（连通域 + 线匹配 + 形状匹配）
- 消除结算：`MatchTicking`
- 重力求解：垂直下落、斜向下落、Spawner 补充
- 可行步提示：`FindAllPossibleMatch` + Hint 指示器
- 扩展动作：`IBoardAction`（例如火箭推进）

### 运行时主循环

1. 处理输入与交换
2. 处理下落/弹跳
3. 处理匹配检测
4. 处理匹配删除
5. 处理空格填充
6. 若稳定则刷新可行步、可能触发结算界面

### 表现层

| 系统 | 技术方案 | 说明 |
|------|----------|------|
| UI | Unity UI Toolkit | 主界面、结算、设置、商店、道具栏、调试菜单 |
| VFX | Visual Effect Graph + `VFXPoolSystem` | 预实例化与轮询回收，避免频繁创建销毁 |
| 音频 | 双音乐源 + SFX 源队列 + AudioMixer | 支持交叉淡入淡出，三段音量控制 |

---

## 关卡制作

项目采用 Tilemap 作为"编辑期语义层"，运行时转为内存棋盘结构：

- `GemPlacerTile`：定义可放置格和初始宝石
- `GemSpawner`：定义刷新生成点
- `ObstaclePlacer`：定义障碍放置

### 创建新关卡

1. 使用场景模板 `LevelTemplate.scenetemplate` 创建新场景
2. 在 `LevelData` 组件中设置：
   - 关卡名称
   - 最大步数
   - 目标宝石类型及数量
3. 在 Grid 下的 Tilemap 中编辑：
   - **Background**：视觉背景层
   - **Logic**：逻辑层（生成运行时棋盘数据）

详细说明见 `Assets/GemHunterMatch/Documentation/NewLevel.md`

---

## 二次开发指南

### 新增特殊宝石

1. 新建类继承 `BonusGem`，实现 `Use(...)`
2. 在 `Use(...)` 内通过 `Board.CreateCustomMatch` 或 `BoardAction` 影响棋盘
3. 配置 `MatchShape`，定义触发形状（是否可旋转/镜像）
4. 将该宝石加入 `GameSettings.BonusSettings.Bonuses`
5. 在场景中验证：触发形状 → 生成宝石 → 释放效果

### 新增障碍

1. 继承 `Obstacle`，实现状态推进和 `Clear()`
2. 如需锁格/解锁，调用 `Board.ChangeLock(...)`
3. 通过 `ObstaclePlacer` Tile 放置到关卡
4. 验证与普通消除、强制消除（Bonus）的交互一致性

### 新增战内道具

1. 继承 `BonusItem` 并实现 `Use(target)`
2. 如为"释放特殊宝石型"可复用 `BonusGemBonusItem` 方案
3. 新建商店项（继承 `ShopSetting.ShopItem`）并挂接到 `ShopSettings.Items`
4. 验证购买、扣币、底栏显示、使用次数递减

---

## 文档

| 文档 | 路径 | 说明 |
|------|------|------|
| 项目总览 | `Docs/PROJECT_OVERVIEW_CN.md` | 玩法与技术架构详解 |
| 开发者上手指南 | `Docs/DEVELOPER_ONBOARDING_CN.md` | 快速上手、代码阅读路径、调试入口 |
| 关卡制作说明 | `Assets/GemHunterMatch/Documentation/NewLevel.md` | 新关卡创建流程 |

---

## 许可

本项目为学习/演示用途的样例项目。
