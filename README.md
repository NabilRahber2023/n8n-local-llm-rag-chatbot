# n8n Local LLM RAG Chatbot

An AI-powered Retrieval-Augmented Generation (RAG) chatbot built with n8n, Ollama, Qwen2.5, Nomic Embeddings, and Pinecone.

The project enables users to ask questions about uploaded documents and receive context-aware answers using a locally hosted Large Language Model (LLM).

## Project Overview

This project implements an end-to-end RAG pipeline that combines document ingestion, vector embeddings, semantic retrieval, and local LLM-based question answering.

The system retrieves relevant document chunks from Pinecone and uses Ollama's Qwen2.5 model to generate responses based on the retrieved context.

## Key Features

- Document ingestion and processing
- Automatic text splitting and chunking
- Local LLM integration using Ollama
- Semantic search with vector embeddings
- Pinecone vector database integration
- Context-aware AI question answering
- Conversation memory using n8n Simple Memory
- Document-grounded responses
- Basic handling of unsupported information

## Technology Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow automation and orchestration |
| Ollama | Local LLM runtime |
| Qwen2.5 3B | Chat and response generation |
| Nomic Embed Text | Text embedding generation |
| Pinecone | Vector database |
| FastAPI | Local authentication proxy |
| Cloudflare Tunnel | Secure connectivity to local services |

## System Architecture

### 1. Document Ingestion Pipeline

The ingestion workflow processes documents and stores their vector representations in Pinecone.

**Workflow:**

Google Drive → Download File → Default Data Loader → Recursive Character Text Splitter → Ollama Embeddings → Pinecone Vector Store

### 2. RAG Retrieval and Q&A Pipeline

The retrieval workflow allows users to ask questions about the indexed documents.

**Workflow:**

Chat Trigger → AI Agent → Ollama Chat Model + Simple Memory + Pinecone Vector Store Tool

The Pinecone retrieval component uses Ollama Embeddings to convert queries into vectors and retrieve relevant document chunks.

### 3. Model Configuration

**Chat Model**
- Runtime: Ollama
- Model: Qwen2.5 3B

**Embedding Model**
- Model: nomic-embed-text
- Embedding dimension: 768

**Vector Database**
- Provider: Pinecone
- Similarity metric: Cosine

## Testing and Validation

The workflow was tested using document-based questions.

| Test | Result |
|---|---|
| Document topic identification | Successful |
| Technology extraction | Successful |
| Random Forest identification | Successful |
| Unsupported information handling | Tested successfully |
| Pinecone document retrieval | Successful |
| Local LLM response generation | Successful |

The ingestion workflow successfully inserted 52 document chunks into the Pinecone namespace used for testing.

## Local Model Connectivity

The project connects n8n Cloud to a locally hosted Ollama instance through an authenticated FastAPI proxy and Cloudflare Tunnel.

This approach allows the cloud-hosted workflow to communicate with the local model runtime without exposing the Ollama service port directly.

Note: Cloudflare Quick Tunnel URLs are temporary and may change between sessions.

## Hardware and Environment

Development environment:
- Operating System: Windows 11
- CPU: AMD Ryzen 5 3600
- RAM: 16 GB
- GPU: AMD Radeon RX 580 8 GB
- Local LLM Runtime: Ollama

## Project Limitations

- Local model performance depends on available hardware resources.
- Cloudflare Quick Tunnel URLs are temporary.
- Simple Memory is intended for experimentation and is not a persistent production memory solution.
- Retrieval accuracy depends on document quality, chunking, and embedding relevance.
- Further evaluation is required before production deployment.

## Future Improvements

- Advanced RAG evaluation and retrieval metrics
- Source citation and document references
- Multi-document knowledge base support
- Improved hallucination control
- Persistent conversation memory
- User authentication and access control
- Production-ready deployment architecture

## Author

**Nabil Rahber**

GitHub: https://github.com/NabilRahber2023

---

*This project was developed as a practical exploration of Retrieval-Augmented Generation, local Large Language Models, semantic search, and workflow automation.*

