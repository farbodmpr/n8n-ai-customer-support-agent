# Local Integration Test Results

## Test Environment

- Operating System: Windows
- Deployment: Docker
- n8n Version: 2.47.4
- AI Runtime: Ollama
- Language Model: Qwen 2.5 3B
- Embedding Model: nomic-embed-text
- Processor: Intel Core i7-1056G7
- RAM: 16 GB
- Paid API Dependencies: None

## Test Results

| ID | Test Scenario | Status |
|---|---|---|
| T01 | Workflow import | PASS |
| T02 | Local Ollama connection | PASS |
| T03 | Automatic workflow execution | PASS |
| T04 | AI response generation | PASS |
| T05 | Product information retrieval | PASS |
| T06 | Return policy retrieval | PASS |
| T07 | Refund policy retrieval | PASS |
| T08 | Human escalation simulation | PASS |
| T09 | Unknown information handling | PASS |
| T10 | Conversational memory | PASS |

## Validation Method

Manual integration testing was performed
using the n8n built-in chat interface
in a local Docker environment.

## Limitations

- Human escalation is simulated.
- Company policies and products are fictional.
- Conversation memory is temporary.
- Production load testing was not performed.
- Results are based on manual local testing.

## Conclusion

The core workflow was successfully executed
in a local environment without paid AI APIs.

This project is a functional portfolio
prototype, not a production-ready
customer support platform.
