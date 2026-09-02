<div align="center">

# 🧠 CogniLearn AI
### *State-of-the-Art Autonomous Adaptive Learning Ecosystem*

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![LangChain](https://img.shields.io/badge/LangChain-Integration-2C2D72?style=for-the-badge&logo=chainlink&logoColor=white)](https://langchain.com)
[![OpenAI](https://img.shields.io/badge/LLM-OpenAI_GPT--4-412991?style=for-the-badge&logo=openai&logoColor=white)](https://openai.com)
[![Gradio](https://img.shields.io/badge/UI-Gradio_Framework-FF7C00?style=for-the-badge&logo=gradio&logoColor=white)](https://gradio.app)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)](LICENSE)

> **CogniLearn AI transcends traditional course delivery by dynamically architecting tailored educational pathways and executing real-time, interactive instruction via a multi-agent orchestrated system.**

[🚀 Quick Start](#-quick-start) • [📐 System Architecture](#-system-architecture) • [⚙️ Core Internals](#%EF%B8%8F-core-internals) • [🦾 Advanced Usage](#-advanced-usage) • [🤝 Contributing](#-contributing)

</div>

---

## Executive Summary

**CogniLearn AI** (formerly EduGPT) is an enterprise-grade, multi-agent pedagogical framework designed to democratize personalized education. Leveraging the principles of the CAMEL framework and state-of-the-art Large Language Models (LLMs), it autonomously curates high-fidelity curricula and delivers adaptive, Socratic-style instruction. 

Traditional learning interfaces fail because they are static. CogniLearn continuously negotiates learning objectives using an orchestrator plane housing *Instructor* and *Teaching Assistant* agents, dynamically streaming the synthesized curriculum directly to a dedicated pedagogical execution agent.

---

## 📐 System Architecture

CogniLearn AI implements a decoupled orchestration model leveraging LangChain primitives.

### Topographical Overview

```mermaid
graph TD;
    Client[Web Client UI] --> Gateway;
    Gateway --> |Topic Request| TaskSpecifier[Task Specifier Agent];
    TaskSpecifier --> |Refined Prompt| Orchestrator;
    
    subgraph Multi-Agent Curriculum Synthesis
        Orchestrator --> |Seed| InsA[Instructor Agent];
        Orchestrator --> |Seed| TasA[TA Agent];
        InsA <--> |Iterative Negotiation| TasA;
    end
    
    InsA --> |Consensus| Summarizer[Summarizer Agent];
    Summarizer --> |Curriculum Payload| StateStore[(Session Memory)];
    
    StateStore --> |Context Injection| PedagogicalEngine[Teaching Agent Engine];
    Client <--> |Live Learning Dialogue| PedagogicalEngine;
```

### Micro-Components
1. **Task Specifier Protocol:** Up-samples user-defined topics into highly specific, actionable learning objectives.
2. **Dual-Agent Consensus Engine:** Facilitates an adversarial/collaborative negotiation between an Expert Instructor and a Curriculum Designer to ensure academic rigor.
3. **Continuous Teaching Controller:** A fully instantiated LLMChain implementation wrapped in Pydantic for strict schema bounds. It strictly implements the finalized curriculum via stateful dialogue chunks.

---

## ⚡ Key Differentiators & Features

| Capability | Technical Abstraction |
|---|---|
| **Autonomous Curriculum Generation** | Agent-to-Agent message passing and simulated reasoning |
| **Stateful Context Retention** | Sliding window and token-aware conversation buffer memory |
| **Real-time Latency Mitigation** | Token-by-token async streaming capabilities via UI yield |
| **Type-Safe Subsystems** | Full Pydantic validation across agent states and I/O pipelines |

---

## 🚀 Quick Start

### 1. Environment Initialization

Require Python 3.10 or higher. We highly recommend using a virtual environment.

```bash
git clone https://github.com/taha-codes09/CogniLearn-AI
cd CogniLearn-AI

# Create virtual environment
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\Scripts\activate

# Install core dependencies
pip install -r requirements.txt
```

### 2. Configuration Secrets

The system expects an OpenAI API Key injected into the environment.

```bash
cp .env.example .env
# Edit .env and supply your OPENAI_API_KEY
```

### 3. Execution

Initialize the Gradio server and backend agents:

```bash
python src/run.py
```

Traverse to `http://localhost:7860` to access the interactive dashboard.

---

## 🛠️ Codebase Structure

```bash
CogniLearn-AI/
├── src/
│   ├── run.py                 # Core routing, UI rendering, and process instantiation
│   ├── generating_syllabus.py # Multi-agent negotiation logic and prompting
│   ├── teaching_agent.py      # LLMChain sub-classes and LLM pedagogical engine
│   └── CogniLearn.ipynb       # Jupyter exploratory notebook
├── requirements.txt           # Dependency closure
└── setup.py                   # Distutils / Setuptools manifest
```

---

## 🦾 Agent Instruction Design (Prompt Engineering)

CogniLearn relies heavily on inception constraints to prevent agents from hallucinating or diverging from their strict roles:
* **The "Instructor" Agent** operates under a rigid instruction set, denying actions beyond specific declarative payload structuring.
* **The "User/Syllabus" Agent** orchestrates progression by conditionally signaling `<TASK_DONE>` based on contextual thresholds.

---

## 🛡️ Best Practices & Support

- **Model Selection:** Default inference is powered by `gpt-4` capabilities for high reasoning. Fallback to `gpt-3.5-turbo` or localized models is achievable by modifying `ChatOpenAI` args in the instantiation blocks.
- **Security:** Never commit your `.env` to source control. Ensure compliance with OpenAI's data privacy regulations.

## 📄 License & Compliance

Distributed under the MIT License. Developed with production-ready paradigms but maintain standard SLA caveats for LLM hallucinations.

---

---

---

---

---

## Author & Contact
- **Author**: Muhammad Taha
- **GitHub**: [@taha-codes09](https://github.com/taha-codes09)
- **Email**: [taha.coder.work@gmail.com](mailto:taha.coder.work@gmail.com)
- **Profile**: [https://github.com/taha-codes09](https://github.com/taha-codes09)

Developed by Taha
