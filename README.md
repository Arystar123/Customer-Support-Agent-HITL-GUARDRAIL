# AI Customer Support Agent

An AI-powered customer support agent built using **AgentSpan, Google Gemini, and Pydantic**. This project demonstrates how an AI agent can handle customer queries, retrieve knowledge-base information, look up orders, and process refund requests with human approval.

## Overview

This project implements an interactive AI customer support system that combines tool calling, conversational memory, structured outputs, input guardrails, and human-in-the-loop approval.

The agent can understand customer requests, retrieve relevant information, inspect order details, and initiate refund operations while requiring human authorization before executing sensitive actions.

## Key Features

- **Conversational AI:** Handles customer queries through an interactive chat interface.
- **Knowledge Base Search:** Retrieves answers from predefined support documentation.
- **Order Lookup:** Fetches order information from a mock database.
- **Refund Processing:** Handles refund requests through an approval-required tool.
- **Human-in-the-Loop:** Pauses execution and asks for human approval before processing refunds.
- **Conversation Memory:** Maintains conversational context using AgentSpan's ConversationMemory.
- **Input Guardrails:** Blocks obvious prompt injection attempts.
- **Structured Outputs:** Uses Pydantic models to maintain consistent response formats.
- **Execution Monitoring:** Uses AgentSpan runtime events to monitor agent execution.

## Tech Stack

- **Python** – Core programming language.
- **uv** – Python package and environment management.
- **AgentSpan** – Agent orchestration, runtime, memory, and tool execution.
- **Google Gemini** – LLM powering the support agent.
- **Pydantic** – Structured output validation and data modelling.
- **Python Dotenv** – Environment variable management.

## Agent Architecture

The system uses a single specialized support agent equipped with multiple tools.

### Available Tools

| Tool | Functionality |
|---|---|
| `search_knowledge_base` | Searches predefined support documentation. |
| `lookup_order` | Retrieves order information using an order ID. |
| `process_refund` | Initiates a refund after human approval. |

### Workflow

1. Customer submits a support query.
2. Input guardrail checks the request for obvious prompt injection attempts.
3. Agent searches the knowledge base for relevant information.
4. If an order-related request is received, the agent can look up the order details.
5. For refund requests, the agent retrieves the order amount.
6. Before executing a refund, the agent explains the intended action.
7. AgentSpan pauses execution and requests human approval.
8. The human approves or rejects the refund.
9. The agent returns a structured response.

## Structured Output

The agent uses a Pydantic model called `SupportResponse`:

```python
class SupportResponse(BaseModel):
    stage: str
    successful: bool
    message: str
```

This ensures that responses follow a consistent structure containing the execution stage, success status, and customer-facing message.

## Project Structure

```text
ai-customer-support-agent/
│
├── agent.py
├── .env
├── .gitignore
├── pyproject.toml
├── uv.lock
└── README.md
```

## Getting Started

### 1. Clone the Repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd ai-customer-support-agent
```

### 2. Create a Virtual Environment

```bash
uv venv
```

Activate the environment on Windows:

```powershell
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
uv add agentspan python-dotenv pydantic
```

### 4. Configure Environment Variables

Create a `.env` file in the project root and configure the credentials required by your AgentSpan Gemini integration.

**Important:** Never upload API keys or your `.env` file to GitHub.

### 5. Run the Application

```bash
uv run python agent.py
```

## Example Interaction

**Customer:**
```text
You: I want a refund for order A100.
```

**Agent:**
```text
I am going to refund $49.99 for order A100.
```

**Human Approval:**
```text
Approval required: refund 49.99 for order A100

Approve? (y/n):
```

The refund operation proceeds only after approval.

## Learning Outcomes

This project demonstrates practical implementation of:

- AI agent development.
- Function and tool calling.
- Human-in-the-loop workflows.
- Conversational memory.
- Input guardrails and prompt injection protection.
- Pydantic structured outputs.
- Streaming agent execution.
- Event-driven execution monitoring.
- Responsible handling of sensitive agent actions.

## Future Improvements

- Integrate a real database instead of the mock database.
- Connect a real order management system.
- Add persistent conversation storage.
- Improve prompt injection detection.
- Add authentication and role-based approval.
- Implement refund transaction verification.
- Add logging and error-handling mechanisms.
- Build a web-based customer support interface.

---

**Built with Python, uv, AgentSpan, Google Gemini, and Pydantic.**
