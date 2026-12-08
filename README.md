# n8n Local LLM RAG Chatbot

An n8n-based Retrieval-Augmented Generation (RAG) demo using local Ollama models and Pinecone.

## Workflows
- **Document ingestion:** Google Drive → Default Data Loader → Recursive Character Text Splitter → Nomic embeddings → Pinecone.
- **RAG retrieval & Q&A:** Chat Trigger → AI Agent (Qwen2.5 3B) with Simple Memory and a Pinecone Vector Store retrieval tool; Nomic embeddings power query retrieval.

## Technology stack
- n8n Cloud — workflow orchestration
- Ollama + Qwen2.5 3B — local chat model
- Ollama + `nomic-embed-text:latest` — embeddings (768 dimensions)
- Pinecone — vector storage and semantic retrieval
- FastAPI authenticated proxy + Cloudflare Tunnel — connectivity from n8n Cloud to local Ollama

## Repository contents
- `workflows/document-ingestion.json`
- `workflows/rag-retrieval-qa.json`
- `screenshots/rag-workflow.png`

## Setup
1. Import the required JSON workflow into your n8n instance.
2. Create and select your own Google Drive, Pinecone, and Ollama credentials.
3. Replace the Google Drive file ID placeholder and Pinecone namespace placeholders.
4. Use a Pinecone index configured for 768-dimensional vectors and the same embedding model used during ingestion.
5. Run ingestion once, then test the chat workflow with questions grounded in the indexed document.

## Security
The committed exports have credential objects removed and the original Drive file identifier replaced. Never commit API keys, proxy tokens, private documents, or temporary tunnel URLs.

## Validation
In the development test, the ingestion workflow inserted 52 document chunks. The Q&A workflow was tested for document topic identification, technology extraction, and abstaining when a specific algorithm purpose was not stated in the retrieved content. These are initial functional checks, not a formal accuracy benchmark.

## Screenshot
![RAG workflow architecture](screenshots/rag-workflow.png)

## Author
Nabil Rahber — https://github.com/NabilRahber2023
