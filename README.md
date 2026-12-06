# NovaStore — Local AI Customer Support Agent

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
