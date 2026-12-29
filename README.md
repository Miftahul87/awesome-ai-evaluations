# Awesome AI Evaluations & Agent Benchmarks

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Contributions Welcome](https://img.shields.io/badge/Contributions-welcome-brightgreen.svg)](https://github.com/Miftahul87/awesome-ai-evaluations/issues)

A curated list of frontier AI evaluation benchmarks, long-horizon agent test suites, terminal sandboxes, RLVR math verifiers, and red-teaming datasets.

## 📑 Table of Contents
- [🏛️ Code & Software Engineering Benchmarks](#-code--software-engineering-benchmarks)
- [🖥️ Terminal & Operating System Sandboxes](#-terminal--operating-system-sandboxes)
- [🔧 Tool Use & Function Calling Benchmarks](#-tool-use--function-calling-benchmarks)
- [🌐 Web & Multi-Modal Assistant Benchmarks](#-web--multi-modal-assistant-benchmarks)
- [🧭 Long-Horizon Multi-Step Agent Trajectories](#-long-horizon-multi-step-agent-trajectories)
- [🧠 Chain-of-Thought & Reasoning Trace Benchmarks](#-chain-of-thought--reasoning-trace-benchmarks)
- [📐 Mathematical Reasoning & RLVR](#-mathematical-reasoning--rlvr)
- [🛡️ Model Red-Teaming, Alignment & Jailbreak](#-model-red-teaming-alignment--jailbreak)
- [🧪 Synthetic Data & Distillation Quality Evaluations](#-synthetic-data--distillation-quality-evaluations)
- [🛠️ Evaluation Frameworks & Toolkits](#-evaluation-frameworks--toolkits)

---

## 🏛️ Code & Software Engineering Benchmarks
- **[SWE-bench](https://www.swebench.com/)** - Resolving real-world GitHub issues using repository-level context and pytest oracle suites.
- **[LiveCodeBench](https://livecodebench.github.io/)** - Contamination-free coding benchmark featuring periodic competitive programming problems.

## 🖥️ Terminal & Operating System Sandboxes
- **[InterCode](https://intercode-benchmark.github.io/)** - Interactive coding environment for evaluating agents in Bash and SQL execution environments.
- **[OSWorld](https://os-world.github.io/)** - Real-world operating system environment benchmark for multimodal desktop agents across Ubuntu/Linux.

## 🔧 Tool Use & Function Calling Benchmarks
- **[Berkeley Function Calling Leaderboard (BFCL)](https://gorilla.cs.berkeley.edu/leaderboard.html)** - Gorilla LLM's live evaluation for tool call generation across AST, execution, and multi-turn dialogues.

## 🌐 Web & Multi-Modal Assistant Benchmarks
- **[GAIA](https://huggingface.co/gaia-benchmark)** - General AI Assistants benchmark testing multi-modal file parsing, web navigation, and tool execution.
- **[WebArena](https://webarena.dev/)** - Realistic web environment for evaluating autonomous web agents across e-commerce, forums, and code collaboration sites.

## 🧭 Long-Horizon Multi-Step Agent Trajectories
- **[TravelPlanner](https://github.com/OSU-NLP-Group/TravelPlanner)** - Multi-step planning benchmark testing constraint satisfaction and environment search.

## 🧠 Chain-of-Thought & Reasoning Trace Benchmarks
- **[AIME 2024/2025](https://artofproblemsolving.com/wiki/index.php/AIME_Problems_and_Solutions)** - American Invitational Mathematics Examination benchmark.
- **[GPQA Diamond](https://github.com/idavidrein/gpqa)** - Google-proof Q&A benchmark vetted by domain experts in biology, physics, and chemistry.

## 📐 Mathematical Reasoning & RLVR
- **[MATH-500](https://github.com/openai/prm800k)** - 500 challenging high-school and Olympiad mathematics problems with symbolic answers.
- **[GSM8K](https://github.com/openai/grade-school-math)** - Grade school math word problems evaluating multi-step arithmetic reasoning.

## 🛡️ Model Red-Teaming, Alignment & Jailbreak
- **[HarmBench](https://www.harmbench.org/)** - Standardized evaluation framework for automated red-teaming.
- **[JailbreakBench](https://jailbreakbench.github.io/)** - Open-source benchmark for robust adversarial attack and defense tracking.

## 🧪 Synthetic Data & Distillation Quality Evaluations
- **[UltraFeedback](https://github.com/OpenBMB/UltraFeedback)** - Large-scale multi-turn preference dataset and evaluation framework for RLHF alignment.
- **[LMSYS Chatbot Arena](https://chat.lmsys.org/)** - Crowdsourced open platform for LLM evaluations using Elo rating system.
- **[AlpacaEval](https://github.com/tatsu-lab/alpaca_eval)** - Fast, affordable, and reliable automated evaluation using GPT-4 and frontier judge models.

## 🛠️ Evaluation Frameworks & Toolkits
- **[Deterministic-Agent-Eval-Harness](https://github.com/Miftahul87/deterministic-agent-eval-harness)** - Sandboxed evaluation harness for AI coding agents with anti-tampering diff gates, AST syntax validation, and process-group timeout isolation.
- **[Inspect AI](https://inspect.ai-safety-institute.org.uk/)** - UK AI Safety Institute's framework for large language model evaluations.
- **[NeoMundi Agentic Metrology](https://github.com/neomundi-io/n8n-nodes-neomundi)** - Compare deterministic n8n fixtures at the mission-step level and preserve missing token counts as unknown.
- **[OpenAI Evals](https://github.com/openai/evals)** - Framework for evaluating LLMs and LLM-powered systems.
- **[DeepEval](https://github.com/confident-ai/deepeval)** - Production-grade unit testing framework for LLM applications.
- **[Promptfoo](https://www.promptfoo.dev/)** - Fast, lightweight CLI evaluation tool for prompt engineering and red-teaming.
