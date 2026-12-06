# Architecture

```mermaid
flowchart TD
 A[Chat Trigger] --> B[Validate and Classify] --> C{Valid?}
 C -- No --> D[Reject]
 C -- Yes --> E[Ollama Embed API] --> F[Cosine Rank or Keyword Fallback] --> G[AI Agent]
 H[Qwen] -.-> G
 I[Session Memory] -.-> G
 J[Policy Lookup Tool] -.-> G
 G --> K[Response and Simulated Ticket Log]
```

Six fictional policy chunks are embedded together with the query; the top three are injected into the agent prompt. This is lightweight vector retrieval without a persistent vector database. The agent can also invoke a read-only policy tool. The router is implemented in the final Code node: explicit escalation rules or model errors create a simulated ticket ID. Logs are execution outputs, not an external ticketing service. Input checks are basic and not a comprehensive DLP system. No external service receives messages in the intended local configuration.
