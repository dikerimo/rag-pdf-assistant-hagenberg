# rag-pdf-assistant-hagenberg

A RAG pipeline that answers questions over a corpus of tech PDF documents about Hagenberg. Built with LangChain, ChromaDB, and Ollama, tested on Azure ML.

## How it works

1. Loads all PDFs from the `docs/` folder
2. Splits them into overlapping text chunks
3. Generates embeddings using `nomic-embed-text` via Ollama
4. Stores them in a ChromaDB vector database in `/tmp`
5. Retrieves the most relevant chunks for a given query
6. Passes them to an LLM to generate a grounded answer with source citations

## Stack

- LangChain
- ChromaDB
- Ollama (nomic-embed-text + ministral-3:14b)
- Azure ML

## Setup

```bash
pip install langchain langchain-chroma langchain-ollama langchain-community pypdf
ollama pull nomic-embed-text
ollama pull ministral-3:14b
```

## Notes

- The vector database is built fresh on each run and stored in `/tmp`, so no persistence needed
- If the answer is not found in the documents, the model will say so rather than hallucinate