# Day 8 – AI Workforce with a Supervisor

## Business Name
Bloom & Bliss Flower Shop

## Objective
To build a coordinated AI workforce for a flower shop using LangGraph. A supervisor manages the Marketing, Sales & Support, and Operations agents and decides which agent should handle each task.

## Task Description
In Day 8, the two-agent workflow from Day 7 is expanded into a three-agent team. A supervisor coordinates the agents using shared state and routing logic. The workflow supports customer enquiries, marketing drafts, owner approval, order processing and invoice generation.

## Agents Implemented

### 1. Marketing Agent
- Prepares promotional messages and festival offers.
- Drafts content for the owner to review.
- Does not publish posts without owner approval.
- Must not invent flower prices or offers.

### 2. Sales & Support Agent
- Responds to customer enquiries.
- Checks flower or bouquet prices and availability using the available tools.
- Collects complete order details.
- Prepares the order for owner approval.

### 3. Operations Agent
- Processes orders only after owner approval.
- Saves approved order details.
- Generates invoice information and an order confirmation.

### 4. Supervisor
- Receives the customer request and checks the workflow state.
- Selects the next agent based on the task.
- Tracks completed agents using the `done` list.
- Decides when the task is finished.

## Workflow
Customer Request → Supervisor → Marketing / Sales & Support → Owner Approval → Operations → Invoice / Response

## Concepts Implemented
- Multi-Agent Workforce
- Supervisor Pattern
- Agent Role Cards
- Shared-State Contract
- State Management
- Conditional Routing
- One Writer per Important State Key
- Recursion Limit to Prevent Infinite Loops
- Logging
- End-to-End Workflow

## Technologies Used
- Python
- LangChain
- LangGraph
- Groq API
- Pydantic
- VS Code
- CSV
- Logging

## Files Included

| File | Description |
|---|---|
| `app.py` | Runs the AI workforce and handles user interaction |
| `team.py` | Defines TeamState, supervisor and graph workflow |
| `agents.py` | Contains Marketing, Sales & Support, owner approval and Operations agents |
| `tools.py` | Contains the model, flower catalogue, price and order tools |
| `requirements.txt` | Required Python libraries |
| `.env` | Stores API keys securely |
| `.gitignore` | Prevents sensitive files from being uploaded |
| `data/orders.csv` | Stores approved orders |
| `team.log` | Records agent activity |
| `tests/tests.csv` | Contains test cases |

## Outcome
Built a supervisor-based AI workforce in which specialist agents handle separate flower-shop tasks. The supervisor coordinates the workflow, tracks progress and ensures that order processing follows the owner-approval step.
