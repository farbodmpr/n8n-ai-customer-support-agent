# Cleanup after GitHub publication

First export the final working workflow (remove credential references if desired), save synthetic test evidence, and verify the repository can be downloaded and imported. Never commit secrets, execution dumps containing private data, or model weights.

If these models are not used by other projects, run `ollama rm qwen2.5:3b` and `ollama rm nomic-embed-text`. Quit Ollama and uninstall it via Windows Settings > Apps if no longer needed. Check the Ollama model directory for remaining files only after verifying no other project needs them. Delete the imported demo workflow and its executions in n8n only if desired. Keep the existing Docker container, volumes and unrelated workflows. Delete the extracted project folder only after verifying GitHub contains the final version. Do not run Docker system prune or delete shared volumes.
