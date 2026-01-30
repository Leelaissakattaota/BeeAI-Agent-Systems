# 🐝 BeeAI Framework: Enterprise-Grade Agentic Systems

![Python](https://img.shields.io/badge/Python-3.11-blue.svg)
![Framework](https://img.shields.io/badge/BeeAI-Framework-yellow.svg)
![IBM](https://img.shields.io/badge/Powered%20By-IBM%20Research-darkblue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

**BeeAI Framework** is a cutting-edge, open-source platform for building production-ready AI agents. This project demonstrates a progressive journey from basic LLM conversations to sophisticated, multi-agent architectures using IBM's Granite, OpenAI's GPT, and Meta's Llama models.

---

## 🌟 Key Features Mastered

* **🤖 Advanced Agent Patterns:** Implemented the **ReAct (Reasoning and Acting)** pattern to ensure agents think before and after each tool usage.
* **🧠 Systematic Reasoning:** Integrated the **Think Tool** to provide explicit, visible step-by-step reasoning processes.
* **🤝 Multi-Agent Coordination:** Orchestrated a team of specialized agents using the **Handoff Tool** to delegate complex tasks.
* **🔒 Production Security:** Applied **Human-in-the-Loop (HITL)** controls through `AskPermissionRequirement` for sensitive operations.
* **📊 Structured Data:** Leveraged **Pydantic schemas** and `create_structure()` for type-safe, reliable AI outputs.

---

## 🏗️ Multi-Agent Architecture

In the final evolution of this project (`t12.py`), a specialized "AI Team" works together to solve complex travel planning requirements.

| Agent | Role | Specialized Expertise |
| :--- | :--- | :--- |
| **Travel Coordinator** | Main Interface | Orchestration, synthesis, and inter-agent handoffs. |
| **Destination Expert** | Research | Analysis of landmarks, safety, and travel logistics. |
| **Meteorologist** | Weather | Climate patterns and seasonal travel recommendations. |
| **Language Expert** | Cultural Guide | Linguistic guidance, etiquette, and social norms. |



---

## 🛠️ Project Progression

The repository follows a 12-step technical progression:

1.  **Foundations:** Environment setup and basic chat model interactions (`t1` - `t2`).
2.  **Templates & Structure:** Reusable prompt templates and type-safe data extraction (`t3` - `t4`).
3.  **Agent Evolution:** Building the `RequirementAgent` with memory and instructions (`t5`).
4.  **Tool Integration:** Enhancing agents with Wikipedia search and systematic reasoning (`t6` - `t7`).
5.  **Behavioral Control:** Enforcing strict execution orders and ReAct trajectories (`t8` - `t9`).
6.  **Enterprise Security:** Implementing human approval workflows and custom tool development (`t10` - `t11`).
7.  **Multi-Agent Planner:** Final orchestration of a specialized travel planning crew (`t12`).



---

## 🚀 Installation & Usage

### 1. Environment Setup
```bash
# Install BeeAI framework and dependencies
pip install openai==1.99.9 beeai-framework[wikipedia]==0.1.35 pydantic==2.11.7


---

