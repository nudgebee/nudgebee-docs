---
sidebar_label: Ollama
sidebar_position: 1
---

# Using Ollama with NudgeBee (GPU Machine)

## Overview
This guide shows how to run open-source models with Ollama on a GPU machine, and how to configure the NudgeBee RAG server to use one for embeddings and the LLM server to use another for inference.


## **Prerequisites**

Before proceeding, ensure you have:
- A machine with a compatible NVIDIA GPU (CUDA enabled)
- Installed **Ollama** with GPU support
- Docker installed (if using a containerized setup)
- The NudgeBee RAG server and LLM server properly configured to interact with the deployed models


## **Step 1: Install Ollama with GPU Support**

1. Install Ollama:
   ```bash
   curl -fsSL https://ollama.ai/install.sh | sh
   ```
2. Verify Ollama installation:
   ```bash
   ollama --version
   ```
3. Ensure GPU support is enabled:
   ```bash
   nvidia-smi
   ```
   If the GPU is detected, proceed with model deployment.


## **Step 2: Pull Models into Ollama**

1. Pull a model for the LLM server and a dedicated embedding model for the RAG server, for example:
   ```bash
   ollama pull llama3.1:8b
   ollama pull nomic-embed-text
   ```
2. Verify that the models are available:
   ```bash
   ollama list
   ```


## **Step 3: Run the Ollama Model**

1. Start the Ollama model as a background service:
   ```bash
   ollama run llama3.1:8b
   ```
   This keeps the model ready to accept queries.
2. Test the model:
   ```bash
   ollama run llama3.1:8b "Hello, how can I help?"
   ```


## **Step 4: Configure NudgeBee RAG Server to Use Ollama**

Update the environment variables in the NudgeBee RAG server to connect to the embedding model:

### **Environment Variables for RAG Server**

```bash
EMBEDDINGS_PROVIDER=ollama
EMBEDDINGS_MODEL_NAME=<Embedding model name in Ollama>
EMBEDDINGS_PROVIDER_API_ENDPOINT=<Ollama embeddings endpoint URL>
```

## **Step 5: Configure NudgeBee LLM Server to Use Ollama**

NudgeBee talks to Ollama through its OpenAI-compatible endpoint, using the **custom** provider. In the UI, choose **custom** in **Admin → Integrations → LLM → Add LLM Provider** and enter the base URL including `/v1` (for example `http://ollama.example.com:11434/v1`). With environment variables:

### **Environment Variables for LLM Server**

```bash
LLM_PROVIDER=custom
LLM_MODEL_NAME=<Model name in Ollama>
LLM_PROVIDER_API_KEY=<if Ollama is configured with security>
LLM_PROVIDER_API_ENDPOINT=<Ollama base URL including /v1>
```

## **Conclusion**

Your models now run with Ollama on a GPU machine. The NudgeBee RAG server uses the embedding model, and the LLM server uses the other one for inference.

## Related

- [Add an LLM Provider](../add-llm-provider.md)
- [LLM Integrations](../index.md)
