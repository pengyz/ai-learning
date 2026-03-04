# 阶段二：核心进阶期

> 周期：5 个月（20 周） | 每周 8-10 小时 | 工作日每日 1h + 周末 3h

## 阶段目标

打通「进化算法 + 深度学习 + 强化学习」核心链路，落地多目标泛化、自调整进化规则、神经进化进阶 Demo，掌握自我进化的核心进阶逻辑。

## 时间分配调整

与阶段一相比，实操比重增大：工作日 20min 理论 + 40min 编码，周末 1h 理论 + 2h 实操/训练。

---

## 第 1 个月（第 9-12 周）：多目标泛化进化

**核心任务**：用神经进化训练小型 MLP，同时完成字符串匹配、CartPole、迷宫寻路 3 个任务，验证跨任务泛化能力。

**要掌握的概念**：
- 神经网络基础：MLP 结构、前向传播、激活函数（理解到能手写简单 MLP 即可）
- 神经进化核心思想：用进化算法优化神经网络权重（替代梯度下降）
- 多任务适应度函数设计：如何同时评估多个任务的表现
- Gymnasium 环境接口：`reset()`, `step()`, `render()` 基本用法

**要写的代码**：
- `phase2-advanced/month1-multi-task-evolution/simple_mlp.py` — 手写最简 MLP（不用框架，纯 numpy）
- `phase2-advanced/month1-multi-task-evolution/neuro_evolution.py` — 用 GA 优化 MLP 权重
- `phase2-advanced/month1-multi-task-evolution/multi_task.py` — 多任务泛化进化主程序（字符串匹配 + CartPole + 迷宫）
- `phase2-advanced/month1-multi-task-evolution/maze_env.py` — 简单迷宫环境

**建议节奏**：
- 第 9 周：手写 MLP，确保前向传播逻辑正确
- 第 10 周：用 GA 优化 MLP 权重，在单任务上跑通
- 第 11 周：接入 Gymnasium CartPole，实现神经进化控制
- 第 12 周：整合三任务，设计多任务适应度函数，跑通完整系统

**推荐资料**：
- 《动手学深度学习》（PyTorch 版）第 3-4 章：MLP 基础
- Gymnasium 官方文档：CartPole-v1 环境
- 搜索 "neuroevolution python tutorial"

**验收标准**：
- [ ] 手写 MLP 可正确前向传播
- [ ] 神经进化在 CartPole 上能稳定存活 200 步以上
- [ ] 多任务系统可运行，能观察到跨任务泛化的迹象

---

## 第 2 个月（第 13-16 周）：自调整进化规则

**核心任务**：为个体新增调控基因，实现系统自主调整变异率、交叉率等核心超参数。

**要掌握的概念**：
- 调控基因（regulatory genes）：将超参数编码进个体基因组
- 自适应进化策略（Self-Adaptive Evolution Strategy）
- 进化策略（ES）与遗传算法的区别
- 元学习基础概念：学习如何学习

**要写的代码**：
- `phase2-advanced/month2-self-tuning/regulatory_genes.py` — 带调控基因的个体定义（基因组 = 任务基因 + 超参数基因）
- `phase2-advanced/month2-self-tuning/self_adaptive_ga.py` — 自调整 GA 主程序
- `phase2-advanced/month2-self-tuning/benchmark.py` — 与固定参数方案的对比实验

**建议节奏**：
- 第 13 周：理解调控基因概念，设计基因组结构
- 第 14 周：实现自调整 GA，在简单问题上跑通
- 第 15 周：在上月的多任务问题上测试自调整效果
- 第 16 周：对比实验，确认优于固定参数方案

**推荐资料**：
- 搜索 "self-adaptive mutation rate evolutionary algorithm"
- 搜索 "regulatory genes neuroevolution"

**验收标准**：
- [ ] 调控基因能随进化过程自主调整
- [ ] 在至少一个任务上，自调整方案优于固定参数方案
- [ ] 能解释调控基因的工作原理

---

## 第 3 个月（第 17-20 周）：NEAT 神经进化

**核心任务**：用 NEAT 同步进化神经网络拓扑 + 权重，完成 Atari 简单游戏任务。

**要掌握的概念**：
- NEAT 核心机制：拓扑增长（add node / add connection）、历史标记（innovation number）、物种形成（speciation）
- 拓扑进化 vs 固定拓扑的本质区别
- NEAT-Python 框架使用
- Atari 环境接入（Gymnasium Atari）

**要写的代码**：
- `phase2-advanced/month3-neat-evolution/neat_xor.py` — 用 NEAT 解决 XOR 问题（入门练手）
- `phase2-advanced/month3-neat-evolution/neat_cartpole.py` — NEAT 解决 CartPole
- `phase2-advanced/month3-neat-evolution/neat_atari.py` — NEAT 解决 Atari 简单游戏（如 Pong）
- `phase2-advanced/month3-neat-evolution/config-*.ini` — NEAT 配置文件

**建议节奏**：
- 第 17 周：学习 NEAT 论文核心思想，跑通 NEAT-Python 官方示例
- 第 18 周：用 NEAT 解决 XOR，理解配置文件每个参数
- 第 19 周：接入 CartPole，对比与上月手写神经进化的效果
- 第 20 周：挑战 Atari 简单游戏，观察拓扑自动进化过程

**推荐资料**：
- NEAT-Python 官方文档和示例
- 原始 NEAT 论文（Kenneth Stanley, 2002）— 看摘要和核心图即可
- EvoJAX 官方入门示例

**验收标准**：
- [ ] NEAT 在 XOR 和 CartPole 上均可正常进化
- [ ] Atari 游戏有明显的学习进步（得分随代数上升）
- [ ] 能解释 NEAT 三大核心机制（拓扑增长、历史标记、物种形成）

---

## 第 4 个月（第 21-24 周）：进化 + 强化学习融合

**核心任务**：用进化优化架构，PPO 优化权重，加入内在动机奖励，实现无人工外在奖励的自主探索。

**要掌握的概念**：
- 强化学习基础：MDP、贝尔曼方程、策略梯度
- PPO 算法：裁剪目标函数、优势估计
- 内在动机：好奇心驱动（ICM）、信息增益、随机网络蒸馏（RND）
- 双层优化：外层进化优化架构/超参数，内层 PPO 优化权重

**要写的代码**：
- `phase2-advanced/month4-evo-rl-fusion/simple_ppo.py` — 最简 PPO 实现（单文件，解决 CartPole）
- `phase2-advanced/month4-evo-rl-fusion/curiosity_module.py` — 好奇心内在奖励模块
- `phase2-advanced/month4-evo-rl-fusion/evo_rl.py` — 进化 + PPO 双层优化主程序
- `phase2-advanced/month4-evo-rl-fusion/intrinsic_explore.py` — 内在动机驱动探索实验

**建议节奏**：
- 第 21 周：学习 RL 基础（MDP、贝尔曼方程），理解 PPO 核心思想
- 第 22 周：实现最简 PPO，在 CartPole 上跑通
- 第 23 周：实现好奇心模块，验证内在奖励有效
- 第 24 周：整合进化 + PPO 双层优化，跑通完整系统

**推荐资料**：
- 《强化学习导论》（Sutton）前 4 章
- OpenAI Spinning Up：PPO 部分
- 搜索 "curiosity driven exploration pytorch"

**验收标准**：
- [ ] PPO 在 CartPole 上能稳定达到最高分
- [ ] 好奇心模块能驱动智能体探索新状态
- [ ] 双层优化系统可运行

---

## 第 5 个月（第 25-28 周）：阶段整合

**核心任务**：整合全阶段成果，完成可自主调整进化规则的多任务进化系统。

**要掌握的概念**：
- 系统集成：模块间接口设计、配置管理
- 泛化评估：如何衡量系统在未见任务上的表现
- Transformer 注意力机制核心（为阶段三做铺垫）
- 预训练 / 微调基础概念

**要写的代码**：
- `phase2-advanced/month5-integration/integrated_system.py` — 整合系统主程序
- `phase2-advanced/month5-integration/task_suite.py` — 多任务测试套件
- `phase2-advanced/month5-integration/eval_generalization.py` — 泛化能力评估脚本

**建议节奏**：
- 第 25 周：回顾前 4 个月所有模块，设计整合方案
- 第 26 周：实现整合系统，接入多任务测试套件
- 第 27 周：泛化评估 — 在训练过的任务和未见任务上分别测试
- 第 28 周：学习 Transformer 基础概念（为阶段三铺垫），复盘阶段二

**推荐资料**：
- 《动手学深度学习》第 10 章：注意力机制
- Transformer 极简图解博客（搜索 "The Illustrated Transformer"）

**验收标准**：
- [ ] 整合系统可运行，能在多任务上进化
- [ ] 有泛化评估数据
- [ ] 能解释神经进化与传统深度学习的核心差异
- [ ] 能讲清内在动机驱动持续进化的底层逻辑

---

## 阶段验收标准（全部通过方可进入阶段三）

1. **系统掌握**：能独立完成全量进阶 Demo，清晰解释每个模块的核心作用，可根据任务需求灵活调整系统
2. **概念辨析**：能明确区分神经进化与传统深度学习的核心差异，讲清内在动机驱动持续进化的底层逻辑
3. **实操能力**：可自主设计适应度函数与进化规则，解决简单的多任务优化问题
