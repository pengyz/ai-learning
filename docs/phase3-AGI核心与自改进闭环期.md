# 阶段三：AGI 核心与自改进闭环期

> 周期：4 个月（16 周） | 每周 8-10 小时 | 工作日每日 1h + 周末 3h

## 阶段目标

理解 AGI 自我进化的核心难点，落地最小递归自改进闭环，掌握 AI 对齐核心逻辑，完成从「进化 AI」到「自我改进 AI」的核心跨越。

## 时间分配

工作日 30min 论文/理论 + 30min 编码/调优，周末 1h 前沿内容跟进 + 2h 实操/自改进闭环。

---

## 第 1 个月（第 29-32 周）：本地大模型部署

**核心任务**：本地部署开源大模型（Llama 3 / Mistral 7B 4-bit 量化版），实现基础自反思和代码生成功能。

**要掌握的概念**：
- 大模型基础：Transformer 架构回顾、预训练 / 微调 / 推理的区别
- 量化基础：4-bit 量化原理（了解即可）、GGUF 格式
- Ollama 使用：模型拉取、API 调用、参数配置
- Prompt Engineering 基础：系统提示词、Few-shot、Chain-of-Thought
- 自反思（Self-Reflection）：让模型评估自身输出质量

**要写的代码**：
- `phase3-agi/month1-local-llm/setup_ollama.sh` — Ollama 安装和模型拉取脚本
- `phase3-agi/month1-local-llm/llm_api.py` — 封装 Ollama API 调用（chat / generate / 流式输出）
- `phase3-agi/month1-local-llm/self_reflect.py` — 自反思 Demo：生成 → 自评 → 改进
- `phase3-agi/month1-local-llm/code_gen.py` — 代码生成 Demo：描述 → 生成代码 → 自动运行 → 验证

**建议节奏**：
- 第 29 周：安装 Ollama，拉取模型，跑通基础对话
- 第 30 周：封装 API，学习 Prompt Engineering 基础
- 第 31 周：实现自反思 Demo（生成答案 → 自我评估 → 改进答案）
- 第 32 周：实现代码生成 Demo（描述需求 → 生成代码 → 沙箱运行 → 验证正确性）

**推荐资料**：
- Ollama 官方文档
- Reflexion 论文（读摘要和方法部分）
- 搜索 "LLM self-reflection tutorial"

**验收标准**：
- [ ] Ollama 本地运行正常，API 调用可用
- [ ] 自反思 Demo 可运行，能观察到改进效果
- [ ] 代码生成 Demo 可运行，生成的简单代码能通过验证

---

## 第 2 个月（第 33-36 周）：最小自改进闭环

**核心任务**：实现「自我反思 → 代码生成 → 模型微调 → 能力验证」单轮闭环。

**要掌握的概念**：
- AGI 定义与核心能力：通用智能的四大维度（泛化、推理、学习、规划）
- 递归自改进（RSI）核心逻辑：改进自身 → 更强能力 → 更好改进
- 模型微调基础：LoRA / QLoRA 的原理和使用
- 能力评估基准：如何量化模型在特定任务上的能力变化

**要写的代码**：
- `phase3-agi/month2-self-improve-v1/benchmark.py` — 能力评估基准（数学题、代码题、推理题各一组）
- `phase3-agi/month2-self-improve-v1/data_gen.py` — 用模型自身生成训练数据（自反思 → 提取好的回答）
- `phase3-agi/month2-self-improve-v1/finetune.py` — QLoRA 微调脚本
- `phase3-agi/month2-self-improve-v1/self_improve_v1.py` — 单轮自改进闭环主程序

**建议节奏**：
- 第 33 周：设计能力评估基准，建立 baseline 分数
- 第 34 周：实现数据生成管线（模型生成 → 自评筛选 → 构建训练集）
- 第 35 周：学习 QLoRA，跑通微调流程
- 第 36 周：串联完整闭环，验证微调后分数提升

**推荐资料**：
- 《通用人工智能》前 2 章
- AutoGPT 核心技术博客
- 搜索 "QLoRA fine-tuning tutorial"

**验收标准**：
- [ ] 能力评估基准可量化运行
- [ ] 单轮自改进后，至少一项基准分数有明确提升
- [ ] 能口述 RSI 的核心流程

---

## 第 3 个月（第 37-40 周）：多轮递归自改进 + 对齐

**核心任务**：实现 3 轮以上稳定递归自改进，新增对齐验证机制，确保无能力退化和奖励黑客。

**要掌握的概念**：
- 递归自改进的稳定性问题：能力退化、灾难性遗忘
- 对齐核心问题：奖励黑客（reward hacking）、目标漂移（goal drift）
- 防作弊机制：输出多样性检测、对抗测试集
- 智能爆炸（Intelligence Explosion）基础概念
- 自我指涉的困难：哥德尔不完备定理的启示（了解即可）

**要写的代码**：
- `phase3-agi/month3-recursive-improve/recursive_improve.py` — 多轮递归自改进主程序
- `phase3-agi/month3-recursive-improve/alignment_check.py` — 对齐验证模块（检测奖励黑客、目标漂移）
- `phase3-agi/month3-recursive-improve/anti_cheat.py` — 防作弊机制（输出多样性、对抗测试）
- `phase3-agi/month3-recursive-improve/run_experiment.py` — 多轮实验脚本 + 结果记录

**建议节奏**：
- 第 37 周：将单轮闭环扩展为多轮，观察连续微调是否退化
- 第 38 周：实现对齐检测模块（奖励黑客检测、输出多样性监控）
- 第 39 周：实现防作弊机制，加入对抗测试集
- 第 40 周：跑通 3 轮以上稳定自改进实验，记录完整数据

**推荐资料**：
- OpenAI 对齐研究博客
- 奖励黑客经典综述（读摘要和核心结论）
- 搜索 "catastrophic forgetting LLM fine-tuning"

**验收标准**：
- [ ] 3 轮以上自改进，能力无明显退化
- [ ] 对齐验证可检测到人为注入的奖励黑客行为
- [ ] 能阐述对齐问题的核心难点

---

## 第 4 个月（第 41-44 周）：开放世界具身进化

**核心任务**：基于极简仿真环境，实现内在动机驱动的自主探索与持续进化，完成全学习路径最终闭环。

**要掌握的概念**：
- 具身智能基础：感知-行动闭环、世界模型概念
- 开放世界探索：无固定奖励函数，靠内在动机驱动
- 持续进化：在开放环境中不断发现新行为
- AGI 自我进化的 6 大核心难点总结

**要写的代码**：
- `phase3-agi/month4-embodied-evolution/simple_world.py` — 极简 2D 仿真世界（网格世界，支持物体交互）
- `phase3-agi/month4-embodied-evolution/embodied_agent.py` — 具身智能体（感知 → 决策 → 行动）
- `phase3-agi/month4-embodied-evolution/open_ended_evolution.py` — 内在动机驱动的开放式进化
- `phase3-agi/month4-embodied-evolution/final_report.py` — 全路径最终实验报告脚本

**建议节奏**：
- 第 41 周：搭建极简 2D 仿真世界
- 第 42 周：实现具身智能体，接入内在动机模块（复用阶段二的好奇心模块）
- 第 43 周：实现开放式进化，观察智能体自主发现新行为
- 第 44 周：最终复盘，整理全路径成果，撰写总结

**推荐资料**：
- MineDojo / VOYAGER 官方博客
- 搜索 "open-ended evolution artificial life"
- MuJoCo 入门教程（如用简单环境可用自建的网格世界替代）

**验收标准**：
- [ ] 极简仿真世界可运行，支持基本交互
- [ ] 智能体能自主探索，发现至少 3 种不同行为
- [ ] 全学习路径最终闭环系统完整运行

---

## 阶段验收标准（全路径核心里程碑）

1. **自改进能力**：能独立搭建稳定的递归自改进闭环，实现 3 轮以上模型能力持续提升
2. **理论理解**：能清晰阐述 AGI 自我进化的 6 大核心难点及基础解决方案
3. **对齐意识**：可设计基础对齐机制，有效规避奖励黑客、目标漂移问题
