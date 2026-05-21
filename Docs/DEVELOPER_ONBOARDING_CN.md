# GemHunterMatch 开发者上手指南

项目总览请见：[PROJECT_OVERVIEW_CN.md](PROJECT_OVERVIEW_CN.md)。

## 1. 目标

本文档用于新成员快速上手项目，重点覆盖：

- 如何正确打开并跑通项目
- 建议阅读路径（先看哪里、看什么）
- 常见调试入口
- 第一次改动怎么做
- 二次开发时的最小改动点

## 2. 30 分钟上手路线

### 2.1 启动前准备（5 分钟）

- 安装 Unity Editor 6000.2.3f1（与项目版本保持一致）。
- 使用 Unity Hub 打开项目根目录。
- 首次打开后等待 Package 导入完成，确认 Console 无阻断性报错。

### 2.2 首次运行（5 分钟）

1. 打开场景：Assets/GemHunterMatch/Scenes/Init.unity。
2. 点击 Play，游戏会通过 InitLoader 自动进入主菜单。
3. 在主菜单选择任意关卡（Level1/2/3）进入战斗。

说明：
如果你直接从关卡场景启动，GameManager 在 Editor 下也会按需自动创建，便于局部调试。

### 2.3 必读代码顺序（15 分钟）

建议按“入口 -> 主循环 -> 规则 -> 表现 -> 数据”阅读：

1. 入口与全局
- Assets/GemHunterMatch/Scripts/GameManager.cs
- Assets/GemHunterMatch/Scripts/InitLoader.cs

2. 棋盘主循环
- Assets/GemHunterMatch/Scripts/Board.cs
- Assets/GemHunterMatch/Scripts/BoardCell.cs
- 重点看：CheckInput、DoCheck、MatchTicking、EmptyCheck、FindAllPossibleMatch

3. 关卡规则
- Assets/GemHunterMatch/Scripts/LevelData.cs
- 重点看：Matched、Moved、OnAllGoalFinished、OnNoMoveLeft

4. 表现与 UI
- Assets/GemHunterMatch/Scripts/UI/UIHandler.cs
- Assets/GemHunterMatch/UI/MainUI.uxml
- Assets/GemHunterMatch/UI/MainUI.uss

5. 扩展系统
- 特殊宝石：Assets/GemHunterMatch/Scripts/BonusGem/*.cs
- 战内道具：Assets/GemHunterMatch/Scripts/BonusItem/*.cs
- 商店：Assets/GemHunterMatch/Scripts/ShopItem/*.cs
- 障碍：Assets/GemHunterMatch/Scripts/Obstacle.cs、Assets/GemHunterMatch/Scripts/Crate.cs、Assets/GemHunterMatch/Scripts/TieBlocker.cs

## 3. 常见调试入口

- 关卡内按 F12（Editor/Development Build）可打开 Debug 菜单，快速投放宝石验证规则。
- 验证步数与目标事件：
- 观察 LevelData.OnMoveHappened
- 观察 LevelData.OnGoalChanged
- 观察胜负事件是否只触发一次
- 验证交换失败回退：从 Board.TickSwap 的 Forward/Return 路径打断点。

## 4. 第一次改动建议（低风险）

建议从下面任意一项开始，便于熟悉改动链路：

1. 调整提示出现时间
- 修改 GameSettings.InactivityBeforeHint
- 验证 Hint 指示器出现时机

2. 调整关卡步数和目标
- 在关卡场景的 LevelData 组件中修改 MaxMove 与 Goals
- 验证 UI 计数同步与胜负结算

3. 调整音量体验
- 在设置菜单拖动三类音量滑条
- 确认 sounds.json 持久化与重启后加载

## 5. 二次开发最小改动点

### 5.1 新增一个特殊宝石

1. 新建类继承 BonusGem，实现 Use(...)
2. 在 Use(...) 内通过 Board.CreateCustomMatch 或 BoardAction 影响棋盘
3. 配置 MatchShape，定义触发形状（是否可旋转/镜像）
4. 将该宝石加入 GameSettings.BonusSettings.Bonuses
5. 在场景中验证：触发形状 -> 生成宝石 -> 释放效果

### 5.2 新增一个障碍

1. 继承 Obstacle，实现状态推进和 Clear()
2. 如需锁格/解锁，调用 Board.ChangeLock(...)
3. 通过 ObstaclePlacer Tile 放置到关卡
4. 验证与普通消除、强制消除（Bonus）的交互一致性

### 5.3 新增一个战内道具

1. 继承 BonusItem 并实现 Use(target)
2. 如为“释放特殊宝石型”可复用 BonusGemBonusItem 方案
3. 新建商店项（继承 ShopSetting.ShopItem）并挂接到 ShopSettings.Items
4. 验证购买、扣币、底栏显示、使用次数递减
