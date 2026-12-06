# NovaStore — Local AI Customer Support Agent

![n8n](https://img.shields.io/badge/n8n-Workflow_Automation-EA4B71?style=for-the-badge&logo=n8n&logoColor=white)
![Ollama](https://img.shields.io/badge/Ollama-Local_AI-000000?style=for-the-badge&logo=ollama&logoColor=white)
![Qwen](https://img.shields.io/badge/Qwen_2.5-3B-615CED?style=for-the-badge)
![Docker](https://img.shields.io/badge/Docker-Local_Deployment-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![RAG](https://img.shields.io/badge/RAG-Knowledge_Retrieval-16A34A?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)
![Cost](https://img.shields.io/badge/Cost-Free-success?style=for-the-badge)

A portfolio prototype built with n8n and Ollama. NovaStore is fictional. No paid API, external backend, or live customer integration is required.

## Features
- Chat interface, local Qwen agent, policy lookup tool and five-turn session memory.
- Vector RAG using Ollama embeddings and cosine similarity; keyword fallback if embeddings fail.
- Rule-based intent, urgency and sentiment signals; simulated human handoff.
- Input validation and model-error fallback; structured execution log.

## Quick start
1. Run n8n in Docker Desktop and Ollama on Windows.
2. Run `ollama pull qwen2.5:3b` and `ollama pull nomic-embed-text`.
3. Import `workflows/customer-support.json` in n8n using Import from File.
4. Open Local Qwen and select/create an Ollama credential with base URL `http://host.docker.internal:11434` (no API key).
5. Save, open Chat, and send `What is your return policy?`.
6. Inspect the final node output and run the cases in `tests/cases.json`.

See [setup](docs/SETUP.md), [architecture](docs/ARCHITECTURE.md), and [cleanup](docs/CLEANUP.md).

## Verification status
JSON structure, connection references and selected JavaScript logic checked offline. Actual import, node compatibility, model tool calling, response quality and end-to-end execution on n8n 2.47.4 are not yet verified. No screenshots or passing live test results are fabricated.

## Limitations
In-memory session history is not durable. Policies are embedded on each request for simplicity. Classification is heuristic and English-only. Tickets are simulated and stored only in saved n8n execution output; no ticket database or human notification exists. Execution history may contain customer input; use synthetic data only. Do not expose this unauthenticated demo publicly. The policy JSON is a reference copy; update the two embedded policy arrays in the workflow when editing it. Model output may be inaccurate despite prompting.

---

## Project Validation

The core workflow has been successfully
executed and manually tested in a local
n8n and Ollama environment.

Validated capabilities include:

- Automatic workflow execution
- Local AI response generation
- RAG-based knowledge retrieval
- Customer request classification
- Simulated human escalation
- Unknown information handling

### Test Documentation

- [Local Integration Test Results](tests/LOCAL-TEST-RESULTS.md)
- [Offline Test Results](tests/OFFLINE-RESULTS.md)
- [Manual Testing Guide](tests/MANUAL.md)
- [Test Cases](tests/cases.json)

The project is a functional, locally tested
portfolio prototype with no paid API
dependencies.

## Project Screenshots

### 1. Workflow Architecture

Complete n8n workflow showing the AI agent, input validation, knowledge retrieval, conversational memory, and response processing.

![Workflow Architecture](screenshots/workflow-overview.png)

### 2. Customer Support Conversation

Example of a customer interacting with the locally hosted AI support agent.

![Customer Support Chat](screenshots/customer-chat.png)

### 3. RAG Knowledge Retrieval

Retrieval of relevant company policies from the knowledge base using local embeddings.

![RAG Retrieval](screenshots/rag-retrieval.png)

### 4. Successful Workflow Execution

Successful end-to-end execution of the automated customer support workflow.

![Successful Execution](screenshots/successful-execution.png)
