# n8n Workflow Exports

- `document-ingestion.json`: Google Drive document download, document loader, recursive text splitter, Ollama embeddings, and Pinecone insertion.
- `rag-retrieval-qa.json`: chat trigger, AI Agent, Ollama Qwen2.5 chat model, Simple Memory, Pinecone retrieval tool, and Ollama embeddings.

## Import notes
- These are sanitized workflow exports. Credentials were removed; configure your own Google Drive, Pinecone, and Ollama credentials after import.
- In `document-ingestion.json`, replace `REPLACE_WITH_YOUR_GOOGLE_DRIVE_FILE_ID` with your own Drive file ID.
- In both workflows, replace `YOUR_PINECONE_NAMESPACE` with the namespace containing your vectors.
- Ensure the Pinecone index dimension matches the embedding model (Nomic `nomic-embed-text` uses 768 dimensions in this project).
- The ingestion workflow is inactive by default. Review settings before running to avoid duplicate vector inserts.
