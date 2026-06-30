# FAISS Vector Store with LangChain and Ollama

This project demonstrates how to build a local FAISS vector store from text documents using LangChain and Ollama embeddings. The notebook creates embeddings with the `nomic-embed-text` model, stores them in a FAISS index, and saves the index locally for later reuse.

## What this project does

- Loads documents into a LangChain `Document` list
- Generates embeddings using Ollama
- Builds a FAISS vector store for similarity search
- Saves the index to the `faiss_indexes` folder
- Reloads the saved index for later query workflows

## Project structure

```text
.
├── app.ipynb               # Main notebook workflow
├── requirements.txt       # Python dependencies
├── faiss_indexes/         # Saved FAISS index files
└── README.md              # Project overview and setup guide
```

## Simple I/O architecture diagram

```mermaid
flowchart LR
    A[Text Documents] --> B[LangChain Documents]
    B --> C[Ollama Embeddings]
    C --> D[FAISS Vector Store]
    D --> E[Save Index to faiss_indexes]
    E --> F[Load Index Later]
    F --> G[Similarity Search / Retrieval]
```

## Requirements

Install the Python packages listed in `requirements.txt`:

```bash
pip install -r requirements.txt
```

Make sure Ollama is installed and the embedding model is available:

```bash
ollama pull nomic-embed-text
```

## How to run

1. Open `app.ipynb` in Jupyter Notebook or VS Code.
2. Run the cells in order.
3. The notebook will create and save the FAISS index in the `faiss_indexes` directory.

## Notes

- This example uses a local FAISS index and local embeddings.
- It is suitable for learning vector search workflows with LangChain.
- For production, consider adding metadata filtering, chunking strategies, and a larger document pipeline.
