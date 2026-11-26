Multi-Agent AI Orchestration using LangGraph

Project Overview

This project is a hands-on Proof of Concept (POC) developed to understand how multiple AI agents work together through an orchestration workflow.

The main objective is to explore how two or more specialized agents can collaborate, exchange information, share a common state, and execute tasks in a predefined sequence.

The project uses **Python, LangGraph, and FastAPI** to demonstrate a simple multi-agent architecture.

Instead of implementing all tasks within a single agent, the workflow distributes responsibilities across three specialized agents.

Project Objective

The primary goal is to understand:

- How multiple AI agents work together.
- How an orchestrator manages agent execution.
- How information flows between agents.
- How shared state is maintained across agents.
- How sequential workflows are implemented using LangGraph.
- How external APIs can be integrated into agent workflows.

Architecture

The project consists of three specialized agents coordinated by a central LangGraph orchestrator.

```text
                  User Input
                      |
                      v
              LangGraph Orchestrator
                      |
                      v
              +---------------+
              |  Video Agent  |
              +---------------+
                      |
                Agent Output
                      |
                      v
              +---------------+
              | Translator    |
              | Agent         |
              +---------------+
                      |
                Agent Output
                      |
                      v
              +---------------+
              | Voice Clone   |
              | Agent         |
              +---------------+
                      |
                      v
                 Final Output
```

Agents and Responsibilities

1. Video Agent
- Handles the initial input.
- Demonstrates the first stage of the workflow.
- Produces output for the next agent.

2. Translator Agent
- Receives the previous agent's output.
- Translates the content into prefered Language using an external API.
- Passes the translated information to the next agent.

3. Voice Clone Agent
- Receives translated text.
- Demonstrates integration with an external voice generation API.
- Produces voice generation output.

Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core development |
| LangGraph | Agent orchestration |
| FastAPI | API integration |
| Pydantic | Data validation |
| Requests | External API communication |

How Orchestration Works

The project implements a sequential multi-agent workflow.

1. The user provides an input.
2. The orchestrator initializes the shared workflow state.
3. The Video Agent executes first.
4. Its output is stored in the shared state.
5. The Translator Agent receives the previous output.
6. The translated result is added to the shared state.
7. The Voice Clone Agent receives the translated information.
8. The orchestrator collects the final output.

LangGraph's StateGraph is used to define the workflow, while a shared state object enables information exchange between agents.

Project Structure

```text
Multi-Agent-Orchestration-POC/
│
├── app.py
├── main.py
├── graph.py
├── nodes.py
├── state.py
├── requirements.txt
├── Langraph/
└── README.md
```

Setup Instructions

Clone the repository

```bash
git clone https://github.com/Jeromesam10/Orchestrater-Test.git
```

Navigate to the project

```bash
cd Orchestrater-Test
```

Create virtual environment

```bash
python -m venv venv
```

Activate environment

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

Install dependencies

```bash
pip install -r requirements.txt
```

Run the application

```bash
uvicorn app:app --reload
```

API documentation:

```text
http://127.0.0.1:8000/docs
```

Check the configured application port before running the example.

Key Learnings

Through this POC, the following concepts are explored:

- Multi-agent architecture.
- Agent-to-agent communication through shared state.
- Sequential task execution.
- Workflow orchestration using LangGraph.
- Integration of external APIs.
- Building an API layer using FastAPI.
- Separating responsibilities across specialized agents.

Future Learning Scope

- Implement conditional routing between agents.
- Explore parallel agent execution.
- Add a supervisor agent to coordinate specialized agents.
- Implement error handling and retry mechanisms.
- Explore human-in-the-loop workflows.
- Experiment with dynamic agent selection.



GitHub: https://github.com/Jeromesam10

---

**Project Type:** Learning Project / Proof of Concept (POC)

**Focus:** Understanding Multi-Agent AI Orchestration using LangGraph.
