# Day 7 – Multi-Agent System with Owner Approval

## Business Name
Bloom & Bliss Flower Shop

## Objective
To develop a multi-agent AI system for a flower shop using LangGraph, where customer orders are processed automatically and confirmed only after owner approval.

## Task Description
In Day 7, the AI agent is divided into two agents: Sales & Support and Operations. A human approval step is introduced between these agents to ensure that orders are saved only after the owner's confirmation. The project is moved from Google Colab to VS Code.

## Agents Implemented

### 1. Sales & Support Agent
- Receives customer requests.
- Collects customer and bouquet order details.
- Checks the order information and prepares a draft order.
- Sends the draft order for owner approval.

### 2. Operations Agent
- Receives approved orders.
- Saves order details into `orders.csv`.
- Generates an order confirmation message.

## Human-in-the-Loop
The agent pauses execution and requests owner approval using LangGraph's `interrupt()` function.

- **Yes:** Confirms and saves the order.
- **No:** Rejects the order without saving it.

## Workflow
Customer Request → Sales & Support Agent → Owner Approval → Operations Agent → Order Confirmation

## Concepts Implemented
- Multi-Agent Architecture
- Agent Hand-off through Shared State
- State Management
- Checkpointing
- Human-in-the-Loop
- Interrupt and Resume
- Virtual Environment
- Secure API Key Management
- VS Code Project Setup

## Technologies Used
- Python
- LangChain
- LangGraph
- Groq API
- Pydantic
- VS Code
- CSV
- Python-dotenv

## Files Included

| File | Description |
|---|---|
| `app.py` | Main application |
| `graph.py` | Agent workflow and approval logic |
| `tools.py` | Flower prices, tools and order-saving functions |
| `requirements.txt` | Required Python libraries |
| `.env` | Stores API keys securely |
| `.gitignore` | Protects sensitive files from being uploaded |
| `data/orders.csv` | Stores approved orders |
| `tests/tests.csv` | Contains test cases |

## Outcome
Implemented a two-agent flower shop order workflow with owner approval. Orders are saved only after the owner confirms them.
