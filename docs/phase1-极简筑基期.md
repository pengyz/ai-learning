# 阶段一：极简筑基期

> 周期：2 个月（8 周） | 每周 8-10 小时 | 工作日每日 1h + 周末 3h

## 阶段目标

用最少时间吃透自我进化底层逻辑，补充必要数学基础，完全掌握基础遗传算法 Demo，实现独立修改、调优、排障。

## 核心原则

- 学 1 个核心知识点 → 写 10 行代码验证，禁止攒理论
- 数学公式卡壳不超过 3 天，先跑通代码再回头补
- 每日最低 5 分钟保底，不允许中断

---

## 第 1-2 周：基础遗传算法

**核心任务**：不依赖第三方库，从零实现遗传算法，吃透全量代码逻辑。

**要掌握的概念**：
- 种群、个体、基因、适应度函数
- 选择算子：轮盘赌选择、锦标赛选择
- 交叉算子：单点交叉、两点交叉、均匀交叉
- 变异算子：基因位翻转、变异率的作用
- 模式定理、积木块假设（理解即可，无需推导）

**要写的代码**：
- `phase1-foundation/week01-02-genetic-algorithm/simple_ga.py` — 最简遗传算法（目标：进化出目标字符串）
- `phase1-foundation/week01-02-genetic-algorithm/ga_class.py` — 重构为面向对象版本，支持多种选择/交叉策略切换
- `phase1-foundation/week01-02-genetic-algorithm/experiments.py` — 参数对比实验脚本 + matplotlib 适应度曲线绘制

**实验要求**：
- 对比不同种群大小（50/100/200）、变异率（0.01/0.05/0.1）的收敛速度
- 对比轮盘赌 vs 锦标赛选择 × 单点 vs 两点交叉，至少 4 组实验
- 记录实验结果，能解释每个参数对进化的影响

**推荐资料**：
- 《遗传算法入门到精通》前 3 章
- 3Blue1Brown 概率论：期望与分布（通勤看）
- 搜索 "genetic algorithm python tutorial from scratch" 入门博客

**验收标准**：
- [ ] Demo 可独立运行，能进化出目标字符串
- [ ] 能口述每个核心参数的作用
- [ ] 有至少 4 组实验对比数据

---

## 第 3-4 周：多目标优化 + 精英保留

**核心任务**：为 Demo 新增多目标优化和精英保留机制，解决进化停滞问题。

**要掌握的概念**：
- 多目标优化：Pareto 最优、Pareto 前沿、Pareto 支配关系
- 非支配排序（NSGA-II 核心思想）、拥挤度距离
- 精英保留策略
- 进化停滞诊断：种群多样性下降、过早收敛
- 自适应变异率：多样性低时自动增大变异率

**要写的代码**：
- `phase1-foundation/week03-04-multi-objective/multi_objective_ga.py` — 支持多目标的 GA（含 Pareto 排序、拥挤度距离）
- `phase1-foundation/week03-04-multi-objective/optimized_ga.py` — 精英保留 + 自适应变异率的优化版本

**实验要求**：
- 可视化 Pareto 前沿
- 对比：无精英保留 vs 有精英保留，固定变异率 vs 自适应变异率
- 确认进化效率提升 30% 以上（以收敛代数衡量）

**推荐资料**：
- 搜索 "NSGA-II python tutorial" 找图文入门博客
- 搜索 "elitism genetic algorithm" 和 "adaptive mutation rate"

**验收标准**：
- [ ] 多目标 GA 可运行，Pareto 前沿可视化正常
- [ ] 精英保留 + 自适应变异确实带来效率提升
- [ ] 能解释 Pareto 支配的判定逻辑

---

## 第 5-6 周：元胞自动机与涌现

**核心任务**：实现康威生命游戏和一维元胞自动机，理解"简单规则涌现复杂行为"。

**要掌握的概念**：
- 元胞自动机基本概念：网格、邻域、状态转移规则
- 康威生命游戏 3 条规则（出生、死亡、存活）
- 经典模式：静物（Block）、振荡器（Blinker）、飞船（Glider）
- 一维元胞自动机：Wolfram 规则编号（Rule 30 混沌、Rule 110 计算通用性）
- 涌现：弱涌现 vs 强涌现、自组织临界性基础概念

**要写的代码**：
- `phase1-foundation/week05-06-cellular-automata/game_of_life.py` — 康威生命游戏 + matplotlib 动画可视化
- `phase1-foundation/week05-06-cellular-automata/elementary_ca.py` — 一维元胞自动机（支持输入规则编号）
- `phase1-foundation/week05-06-cellular-automata/custom_rules.py` — 可配置规则的 2D 元胞自动机（可选）

**实验要求**：
- 在不同初始密度（10%/30%/50%）下观察生命游戏的长期演化
- 生成 Rule 30 和 Rule 110 的演化图
- 整理至少 3 种不同规则的演化对比截图

**推荐资料**：
- 《复杂》（梅拉妮·米歇尔）前 5 章
- 搜索 "Conway's Game of Life python matplotlib animation"
- 搜索 "Wolfram elementary cellular automata python"

**验收标准**：
- [ ] 生命游戏可运行，动画可视化正常
- [ ] 一维 CA 可生成经典规则演化图
- [ ] 能用自己的话解释"涌现"是什么

---

## 第 7-8 周：自复制程序 + 阶段总复盘

**核心任务**：实现最简自复制程序，理解冯·诺依曼自复制逻辑；完成筑基期全量复盘和验收。

**要掌握的概念**：
- 冯·诺依曼自复制自动机：构造器 + 蓝图 + 复制器
- Quine：程序打印自身源码的原理
- 自我指涉基础概念（罗素悖论、停机问题了解即可）
- DNA 与自复制的类比：基因型 vs 表现型

**要写的代码**：
- `phase1-foundation/week07-08-self-replication/quine.py` — 标准 Python Quine（不读取文件）
- `phase1-foundation/week07-08-self-replication/self_replicator.py` — 带变异的自复制程序（生成自身变体，变体仍可运行）

**第 8 周复盘重点**：
- 从零重写一个简化版 GA（不看之前代码），检验是否真正掌握
- 检查所有 Demo 能否独立运行，修复遗留问题
- 整理代码，确保有基本注释
- 更新 `progress.md` 阶段一部分

**推荐资料**：
- 搜索 "Python quine explained"
- 搜索 "Von Neumann self-replicating automata"

**验收标准**：
- [ ] Quine 可运行，输出与源码完全一致
- [ ] 自复制变异程序可多轮运行
- [ ] 能口述冯·诺依曼自复制的核心逻辑

---

## 阶段验收标准（全部通过方可进入阶段二）

1. **参数理解**：能独立修改 Demo 所有核心参数，清晰解释每个参数对进化的影响，可快速解决进化停滞问题
2. **概念表达**：能用大白话讲清「程序实现自我进化」的核心逻辑，无需依赖公式
3. **独立编码**：全量实操 Demo 均可独立编写、运行、调优，无复制粘贴
