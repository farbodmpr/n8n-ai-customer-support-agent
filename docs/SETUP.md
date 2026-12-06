# Setup (Windows + Docker Desktop)

Target: n8n 2.47.4, Ollama on Windows, 16 GB RAM. Keep the existing n8n container and volume. No new container is required.

Run `ollama list` and `ollama pull nomic-embed-text` (approximately 274 MB, subject to model version). Qwen 2.5 3B must already be present or run `ollama pull qwen2.5:3b`.

Open n8n, import the JSON file, select the existing Local Ollama credential in Local Qwen, save and open Chat. Do not publish the workflow. The embedding HTTP node uses the Docker host URL directly. If Ollama is installed elsewhere, change both the credential and HTTP URL. Do not expose Ollama to the internet.

Check the Retrieve Relevant Policies node: retrievalMode should be vector. If keyword-fallback, inspect the embedding HTTP output and confirm the model is installed. Check Support Agent for tool/model errors. If the agent fails, capture the exact error; node version or model compatibility may require adjustment. CPU inference can be slow. The final node output includes ticket and classification metadata; Chat displays output text. Keep manual execution saving enabled to inspect logs. Do not use real customer data.
