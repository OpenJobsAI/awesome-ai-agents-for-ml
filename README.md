# Awesome AI Agents for Machine Learning

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)

> A curated collection of open-source projects that use AI agents for machine learning research, training, and experimentation.

The rise of LLM-powered agents is fundamentally transforming how we conduct ML research and engineering. From autonomous scientific discovery to automated Kaggle competitions, AI agents are becoming indispensable collaborators in the ML workflow.

**Last updated: 2026-03-27**

---

## Table of Contents

- [Automated ML Research Agents](#-automated-ml-research-agents)
- [ML Training & Engineering Agents](#-ml-training--engineering-agents)
- [Data Science Agents](#-data-science-agents)
- [Agent Frameworks for ML](#-agent-frameworks-for-ml)
- [RL for Training LLM Agents](#-rl-for-training-llm-agents)
- [ML Agent Benchmarks & Evaluation](#-ml-agent-benchmarks--evaluation)
- [MLOps & Platform Agents](#-mlops--platform-agents)
- [Research Assistants & Paper Agents](#-research-assistants--paper-agents)
- [AI for Science](#-ai-for-science)
- [Software Engineering Agents (ML-applicable)](#-software-engineering-agents-ml-applicable)
- [Key Trends](#-key-trends-2024-2026)
- [Contributing](#contributing)

---

## Automated ML Research Agents

Agents that autonomously conduct ML research — from generating hypotheses to running experiments and writing papers.

| Project | Stars | Description | Highlights |
|---------|-------|-------------|------------|
| [AI-Scientist](https://github.com/SakanaAI/AI-Scientist) | ~12.8k | First fully autonomous system for end-to-end scientific discovery. Published in **Nature**. | Idea generation → experiment → paper writing → automated peer review |
| [AI-Scientist-v2](https://github.com/SakanaAI/AI-Scientist-v2) | ~2.7k | Enhanced version using agentic tree search. First AI-generated paper accepted at **ICLR 2025 workshop**. | Template-free, open-ended exploration across ML domains |
| [autoresearch](https://github.com/karpathy/autoresearch) | ~58k | Karpathy's 630-line tool for autonomous ML experiments. Ran ~700 experiments, found ~20 genuine improvements cutting GPT-2 training time by 11%. | Single GPU, markdown-defined research directions, git-tracked improvements |
| [AI-Researcher](https://github.com/HKUDS/AI-Researcher) | ~5k | Autonomously identifies research gaps, proposes approaches, and executes full research pipeline. **NeurIPS 2025 Spotlight**. | Writer Agent for hierarchical paper generation, web GUI |
| [AgentLaboratory](https://github.com/SamuelSchmidgall/AgentLaboratory) | ~5.4k | End-to-end autonomous research workflow with specialized LLM agents. Introduced AgentRxiv — a preprint server for agent-generated research. | 3-phase research: literature review → experimentation → report writing |
| [Auto-Research](https://github.com/openags/Auto-Research) | ~13 | Framework for fully automated research agents across the entire scientific lifecycle. | Dual-layer memory, Docker/SSH sandbox, session persistence |

## ML Training & Engineering Agents

Agents that automate model training, hyperparameter tuning, ML code generation, and experiment management.

| Project | Stars | Description | Highlights |
|---------|-------|-------------|------------|
| [aideml (AIDE)](https://github.com/WecoAI/aideml) | ~1.2k | ML engineering agent using tree-structured search over solution space. State-of-the-art on Kaggle/MLE-Bench. **ICLR 2025**. | Surpasses 50% of Kaggle participants across 60+ competitions |
| [ML-Agent](https://github.com/MASWorks/ML-Agent) | ~58 | First LLM agent trained via online RL for autonomous ML engineering. 7B model outperforms DeepSeek-R1 (671B) on ML tasks. | RL-based training, cross-task generalization |
| [automl-agent](https://github.com/DeepAuto-AI/automl-agent) | ~112 | Multi-agent LLM framework for full-pipeline AutoML. **ICML 2025**. | Data retrieval → preprocessing → NAS → model deployment |
| [autogluon-assistant (MLZero)](https://github.com/autogluon/autogluon-assistant) | ~263 | Multi-agent system for end-to-end multimodal ML automation with zero human intervention. **NeurIPS 2025**. | 6 gold medals on MLE-Bench Lite, works with 8B LLM |
| [AutoKaggle](https://github.com/multimodal-art-projection/AutoKaggle) | ~287 | Multi-agent system with 5 specialized agents for automating Kaggle competitions. | Reader → Planner → Developer → Reviewer → Summarizer |
| [FLAML](https://github.com/microsoft/FLAML) | ~4.3k | Microsoft's fast library for AutoML and tuning. Economical automation for ML workflows. | Low cost, MLflow integration, foundation model tuning |
| [DATAGEN](https://github.com/starpig1129/DATAGEN) | ~1.7k | AI-driven multi-agent research assistant automating hypothesis generation, data analysis, and report writing. | LangChain + LangGraph, specialized agents, visualization |

## Data Science Agents

Agents for data analysis, feature engineering, data preprocessing, and end-to-end data science workflows.

| Project | Stars | Description | Highlights |
|---------|-------|-------------|------------|
| [DeepAnalyze](https://github.com/ruc-datalab/DeepAnalyze) | ~1.9k | First end-to-end agentic LLM (8B) for autonomous data science. Produces analyst-grade research reports. | Full DS pipeline, multi-format support (CSV/Excel/JSON/XML) |
| [ai-data-science-team](https://github.com/business-science/ai-data-science-team) | ~5.1k | Library of specialized agents for data science workflows + AI Pipeline Studio for visual pipelines. | Data loading/cleaning/EDA/SQL/feature engineering agents |
| [DataMind](https://github.com/zjunlp/DataMind) | ~73 | Scalable data synthesis and agent training for generalist data-analytic agents. 14B model outperforms DeepSeek-V3.1 and GPT-5. **ICLR/AAAI 2026**. | DataMind-12K trajectory dataset, open-source 7B/14B models |
| [DS-Agent](https://github.com/guosyjlu/DS-Agent) | ~231 | Automated data science via LLMs empowered with case-based reasoning. **ICML 2024**. | Case-based reasoning for pipeline construction |
| [LAMBDA](https://github.com/AMA-CMFAI/LAMBDA) | small | Large Model Based Data Agent. Published in **Journal of the American Statistical Association (2025)**. | Statistical analysis powered by LLM |

## Agent Frameworks for ML

General-purpose agent frameworks widely used for building ML workflows and multi-agent ML systems.

| Project | Stars | Description | Highlights |
|---------|-------|-------------|------------|
| [OpenHands](https://github.com/OpenHands/OpenHands) | ~70k | AI-driven development platform. 72% on SWE-Bench Verified. **ICLR 2025**. | Software Agent SDK v1.0, containerized execution, MCP integration |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | ~66k | Multi-agent framework with **Data Interpreter** sub-agent achieving SOTA on ML tasks. | AFlow for automated workflow generation (**ICLR 2025 oral**) |
| [autogen](https://github.com/microsoft/autogen) | ~56k | Microsoft's programming framework for agentic AI with multi-agent conversations. | Code execution, tool use, no-code Studio, .NET support |
| [crewAI](https://github.com/crewAIInc/crewAI) | ~47k | Framework for orchestrating role-playing autonomous AI agents. | Role-based design, A2A support, fast setup |
| [dspy](https://github.com/stanfordnlp/dspy) | ~33k | Framework for programming — not prompting — language models. Stanford. | Automatic prompt optimization, composable modules |
| [langgraph](https://github.com/langchain-ai/langgraph) | ~28k | Build resilient language agents as graphs with durable execution. | Stateful workflows, checkpointing, human-in-the-loop |
| [camel](https://github.com/camel-ai/camel) | ~16.5k | First multi-agent framework. Role-playing collaboration for solving tasks. **NeurIPS 2023**. | OWL multi-agent, OASIS million-agent simulation |
| [AutoAgent](https://github.com/HKUDS/AutoAgent) | ~8.7k | Fully-automated zero-code LLM agent framework. Create agents using natural language alone. | Self-developing agent systems, automatic orchestration |

## RL for Training LLM Agents

Using reinforcement learning to train better LLM agents for ML tasks and beyond.

| Project | Stars | Description | Highlights |
|---------|-------|-------------|------------|
| [rllm](https://github.com/rllm-org/rllm) | ~5.3k | Democratizing RL for LLMs. Agents beat models 50x their size. | GRPO/REINFORCE/RLOO, multi-GPU + single-machine backends |
| [RLinf](https://github.com/RLinf/RLinf) | ~2.9k | RL infrastructure for embodied and agentic AI. | PPO/GRPO/SAC, scalable to large GPU clusters |
| [Agent-R1](https://github.com/AgentR1/Agent-R1) | ~1.3k | Training powerful LLM agents with end-to-end reinforcement learning. | Multi-turn tool calling with E2E RL, process rewards per tool call |
| [MARTI](https://github.com/TsinghuaC3I/MARTI) | ~467 | Multi-agent reinforced training and inference framework. Tsinghua. | Tree search-augmented RL, multi-agent collaboration |
| [AgentGym-RL](https://github.com/WooooDyy/AgentGym-RL) | ~650 | Training LLM agents for long-horizon decision making through multi-turn RL. | Long-horizon task training, multi-turn RL |

## ML Agent Benchmarks & Evaluation

Benchmarks and tools for evaluating how well AI agents perform ML tasks.

| Project | Stars | Description | Highlights |
|---------|-------|-------------|------------|
| [mle-bench](https://github.com/openai/mle-bench) | ~1.4k | OpenAI's benchmark of 75 Kaggle competitions for evaluating ML engineering agents. | Supports AIDE/MLAB/OpenHands scaffolds, pass@k evaluation |
| [MLAgentBench](https://github.com/snap-stanford/MLAgentBench) | ~335 | Stanford. 13 end-to-end ML experimentation tasks (CIFAR-10, BabyLM, etc.). | Supports LangChain/AutoGPT agents, multi-LLM |
| [ML-Bench](https://github.com/gersteinlab/ML-Bench) | ~316 | Yale. Evaluating LLMs and agents for ML tasks on repository-level code. | Real-world ML codebase evaluation |
| [mlrbench](https://github.com/chchenhui/mlrbench) | ~24 | 201 tasks from ICLR/ICML/NeurIPS workshops for evaluating agents on open-ended ML research. | MLR-Agent scaffold, MLR-Judge automated evaluation |

## MLOps & Platform Agents

Agents and platforms for ML deployment, monitoring, and pipeline management.

| Project | Stars | Description | Highlights |
|---------|-------|-------------|------------|
| [mlflow](https://github.com/mlflow/mlflow) | ~25k | Open-source AI engineering platform. 30M+ monthly downloads. | Experiment tracking, agent tracing/evaluation/monitoring |
| [opik](https://github.com/comet-ml/opik) | ~18.5k | Debug, evaluate, and monitor LLM applications and agentic workflows. Includes Agent Optimizer SDK. | Comprehensive tracing, automated evaluations, self-hostable |
| [metaflow](https://github.com/Netflix/metaflow) | ~10k | Netflix's framework for building data science and ML pipelines. Added agentic system support in 2025. | Recursive/conditional steps for agents, Kubernetes |
| [zenml](https://github.com/zenml-io/zenml) | ~5.3k | "One AI Platform from Pipelines to Agents." Run on any infrastructure. | Infrastructure-agnostic, MLflow/W&B integration |
| [weave](https://github.com/wandb/weave) | N/A | W&B toolkit for developing, evaluating, and monitoring AI-powered apps and agents. | LLM-as-judge, execution metrics, GenAI observability |

## Research Assistants & Paper Agents

Agents that help read, search, summarize, and manage ML research papers.

| Project | Stars | Description | Highlights |
|---------|-------|-------------|------------|
| [gpt-researcher](https://github.com/assafelovic/gpt-researcher) | ~26k | Autonomous deep research agent producing factual reports with citations. | Parallelized work, MCP server, multi-LLM support |
| [open_deep_research](https://github.com/langchain-ai/open_deep_research) | ~11k | LangChain's open-source deep research solution with Open Agent Platform UI. | Any LLM via init_chat_model, customizable MCP tools |
| [pasa](https://github.com/bytedance/pasa) | ~1.4k | ByteDance's paper search agent. Surpasses Google Scholar by 37.78% in recall@20. Trained with RL. | Autonomous search/read/reference selection |
| [openpaper](https://github.com/khoj-ai/openpaper) | ~243 | Research library workbench with AI assistant for literature review. | Annotation, AI-powered paper understanding |

## AI for Science

Agents designed for scientific research and discovery powered by ML.

| Project | Stars | Description | Highlights |
|---------|-------|-------------|------------|
| [virtual-lab](https://github.com/zou-group/virtual-lab) | ~652 | Stanford's virtual lab of LLM agents for science. Published in **Nature (2025)** for SARS-CoV-2 nanobody design. | PI agent + specialist team, AlphaFold/Rosetta integration |
| [chemcrow-public](https://github.com/ur-whitelab/chemcrow-public) | ~888 | LLM agent with 18 chemistry tools for synthesis, drug discovery, and materials design. **Nature Machine Intelligence (2024)**. | RDKit/PubChem tools, autonomous synthesis planning |
| [SciToolAgent](https://github.com/HICAI-ZJU/SciToolAgent) | ~399 | Agent framework integrating scientific tools via knowledge graph. **Nature Computational Science (2025)**. | Planner/Executor/Summarizer agents, SciToolKG |

## Software Engineering Agents (ML-applicable)

Originally built for software engineering but increasingly used for ML codebases and research.

| Project | Stars | Description | Highlights |
|---------|-------|-------------|------------|
| [SWE-agent](https://github.com/SWE-agent/SWE-agent) | ~19k | Takes a GitHub issue and automatically fixes it. **NeurIPS 2024**. | Custom agent-computer interface, multi-LLM |
| [mini-swe-agent](https://github.com/SWE-agent/mini-swe-agent) | ~3.5k | 100-line AI agent scoring >74% on SWE-bench Verified. | Minimal, hackable, high-performance |
| [SWE-Gym](https://github.com/SWE-Gym/SWE-Gym) | ~651 | First environment for training real-world software engineering agents. **ICML 2025**. | Training data generation for SWE agents |
| [SWE-smith](https://github.com/SWE-bench/SWE-smith) | ~606 | Toolkit for scaling training data for SWE-agents. **NeurIPS 2025 D&B Spotlight**. | Automated training data generation |
| [Archon](https://github.com/ScalingIntelligence/Archon) | ~190 | Stanford. Architecture search for inference-time techniques. Outperforms GPT-4o by 11-15%. | Generators/fusers/critics/rankers/verifiers |

---

## Key Trends (2024-2026)

1. **Autonomous Research is Real** — Projects like AI-Scientist and autoresearch have produced genuine ML improvements and peer-reviewed papers with minimal human intervention.

2. **Tree Search Dominates** — AI-Scientist v2 and AIDE both use tree search algorithms to explore solution spaces, outperforming linear agent pipelines.

3. **RL for Agent Training is Booming** — Agent-R1, rllm, RLinf, MARTI show that RL-trained agents can match or outperform models 50x their size.

4. **Multi-Agent Collaboration** — MetaGPT, AutoGen, CrewAI, and AutoML-Agent all use specialized agents working together, mirroring real ML team dynamics.

5. **Benchmarks Are Maturing** — Four distinct benchmarks (MLE-bench, MLAgentBench, ML-Bench, MLR-Bench) now cover everything from Kaggle competitions to open-ended ML research.

6. **Coding Agents + ML Converge** — OpenHands and SWE-agent, originally for software engineering, are widely adopted for ML research and debugging.

---

## Contributing

Contributions are welcome! Please read the [contributing guidelines](CONTRIBUTING.md) before submitting a PR.

To add a project:
1. Ensure it is open-source and related to AI agents for ML
2. Add it to the appropriate category in `README.md`
3. Include: project link, approximate stars, description, and highlights
4. Submit a pull request

## License

[MIT](LICENSE)

---

If you find this collection useful, please give it a star and share it with others!
