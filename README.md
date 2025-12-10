# Semantic Caching with RedisVL

A Python implementation of semantic caching using RedisVL and LLMs. This project demonstrates how to cache LLM responses intelligently by leveraging vector embeddings and semantic similarity, reducing redundant API calls and costs.

## Overview

Semantic caching is an advanced caching technique that stores LLM responses based on their semantic meaning rather than exact text matches. When a new query comes in, it's compared against cached queries using vector embeddings. If a semantically similar query is found above a similarity threshold, the cached response is returned instead of calling the LLM.

### Key Benefits

- **Cost Reduction**: Minimize LLM API calls by finding semantically similar cached responses
- **Faster Response Times**: Return cached results for similar queries instantly
- **Intelligent Matching**: Uses vector embeddings for semantic similarity instead of exact string matching
- **Easy Integration**: Simple API for integrating with LangChain and OpenAI

## Architecture

```
┌─────────────┐
│   Query     │
└──────┬──────┘
       │
       ▼
┌──────────────────────┐
│ Generate Embedding   │
│ (Sentence Transformer)
└──────┬───────────────┘
       │
       ▼
┌──────────────────────────────┐
│ Search RedisVL Index         │
│ (Vector Similarity Search)   │
└──────┬───────────────────────┘
       │
       ├─ Similar Match Found? ──────┐
       │                             │
       │ No                          │ Yes
       │                             │
       ▼                             ▼
   Call LLM               Return Cached Response
       │                             │
       ▼                             │
   Cache Response                    │
       │                             │
       └─────────────┬───────────────┘
                     │
                     ▼
              Return to User
```

## Installation

### Prerequisites

- Python >= 3.12
- Redis with RedisSearch module (local or cloud)
- Azure OpenAI credentials
- (can also you models from hugging face)

### Setup

1. Clone the repository:

```bash
git clone <repository-url>
cd semantic_caching
```

2. Install dependencies:

```bash
uv sync
```

3. Configure environment variables:

Create a `.env` file in the project root:

```bash


# Azure OpenAI Configuration
AZURE_OPENAI_ENDPOINT=your_azure_endpoint
AZURE_OPENAI_API_KEY=your_azure_api_key
AZURE_OPENAI_CHAT_MODEL_DEPLOYMENT_NAME=your_chat_deployment
AZURE_OPENAI_CHAT_MODEL_API_VERSION=2024-02-15
AZURE_OPENAI_EMBEDDING_MODEL_DEPLOYMENT_NAME=your_embedding_deployment
AZURE_OPENAI_EMBEDDING_MODEL_API_VERSION=2024-02-15

# Redis Configuration
REDIS_URL=redis://localhost:6379
```

## Project Structure

```
semantic_caching/
├── README.md                 # This file
├── pyproject.toml           # Project dependencies and metadata
├── schema.yaml              # RedisVL index schema configuration
├── main.py                  # Main application entry point
├── sematic_caching.ipynb    # Jupyter notebook with examples and demonstrations
└── .env                     # Environment variables (create this)
```
