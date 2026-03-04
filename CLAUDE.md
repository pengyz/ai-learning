# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## 项目概述

这是一个个人 AI 学习课程仓库，包含为期 12 个月的结构化学习计划，涵盖遗传算法、神经进化、深度学习、强化学习和 AGI 理论。所有文档使用中文编写，与 Claude 交互时也请使用中文。

四个学习阶段：

1. **极简筑基期（2 个月）** — 遗传算法、元胞自动机、自复制程序
2. **核心进阶期（5 个月）** — NEAT 神经进化、深度学习、进化+强化学习融合
3. **AGI 核心与自改进闭环期（4 个月）** — 本地 LLM 部署、递归自我改进、对齐
4. **长期深耕期（持续）** — arXiv 跟踪、系统优化

## 仓库结构

```
ai-learning/
├── CLAUDE.md                         # 本文件 - Claude Code 指引
├── LICENSE                           # MIT 开源协议
├── progress.md                       # 进度跟踪
├── docs/                             # 学习计划与文档
│   ├── 上班族AI自我进化与AGI理论学习执行计划.md  # 总执行计划
│   ├── phase1-极简筑基期.md          # 阶段一详细计划
│   ├── phase2-核心进阶期.md          # 阶段二详细计划
│   ├── phase3-AGI核心与自改进闭环期.md  # 阶段三详细计划
│   └── phase4-长期深耕期.md          # 阶段四指引
├── phase1-foundation/                # 阶段一代码
│   ├── week01-02-genetic-algorithm/  # 基础遗传算法
│   ├── week03-04-multi-objective/    # 多目标优化+精英保留
│   ├── week05-06-cellular-automata/  # 元胞自动机
│   └── week07-08-self-replication/   # 自复制程序
├── phase2-advanced/                  # 阶段二代码
│   ├── month1-multi-task-evolution/  # 多目标泛化进化
│   ├── month2-self-tuning/           # 自调整进化规则
│   ├── month3-neat-evolution/        # NEAT 神经进化
│   ├── month4-evo-rl-fusion/         # 进化+强化学习融合
│   └── month5-integration/           # 阶段整合
└── phase3-agi/                       # 阶段三代码
    ├── month1-local-llm/             # 本地大模型部署
    ├── month2-self-improve-v1/       # 最小自改进闭环
    ├── month3-recursive-improve/     # 多轮递归自改进
    └── month4-embodied-evolution/    # 开放世界具身进化
```

## 关键上下文

- 总执行计划位于 `docs/上班族AI自我进化与AGI理论学习执行计划.md`
- 各阶段详细计划位于 `docs/phase{1-4}-*.md`
- 进度跟踪位于 `progress.md`
- 预期技术栈：Python、PyTorch、NEAT-Python、EvoJAX、Ollama、Gymnasium
- 代码 Demo 应可独立运行 — 学习哲学强调"学 1 个核心概念 → 写 10 行代码验证"
- 作者是有编程经验的程序员，Python 上手即用，时间有限（每周 8-10 小时）

## 编码约定

- 每个 Demo 应为独立可运行的 Python 脚本
- 代码注释使用中文
- 优先使用标准库和指定框架，避免引入不必要的依赖
- 实验结果（图表、数据）保存在对应目录下
