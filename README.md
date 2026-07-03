RAGProductionApp/
│
├── main.py
├── data_loader.py
├── vector_db.py
├── custom_types.py
├── streamlit_app.py
├── uploads/
├── .env
├── requirements
└── README.md




Local Agentic RAG System for PDF Question Answering

Project Overview

This project is a fully local Retrieval-Augmented Generation (RAG) application capable of ingesting PDF documents, converting them into semantic vector representations, storing them inside a vector database, retrieving the most relevant information for a user query, and generating context-aware answers using a locally hosted Large Language Model.

Unlike cloud-based RAG systems, this implementation performs embedding generation, vector search, and language model inference locally, eliminating OpenAI API costs while improving privacy and deployment flexibility.

⸻

Objectives

The project was designed with the following goals:

* Build a production-style Retrieval-Augmented Generation pipeline.
* Eliminate dependency on paid cloud APIs.
* Support ingestion of large PDF documents.
* Implement semantic search using vector embeddings.
* Generate grounded responses using retrieved context.
* Provide an event-driven workflow using Inngest.
* Create a modular architecture that is easy to extend into an AI Agent.

⸻

Key Features

* PDF document ingestion
* Automatic text chunking
* Local embeddings using Ollama
* Semantic vector storage with Qdrant
* Context retrieval
* Local LLM inference using Llama 3.2
* Event-driven execution using Inngest
* Streamlit user interface
* FastAPI backend
* Source attribution
* Fully local execution

⸻

High-Level Architecture

User uploads PDF

↓

Streamlit Frontend

↓

Inngest Event

↓

FastAPI Backend

↓

PDF Loader

↓

Sentence Chunking

↓

Embedding Generation (Ollama)

↓

Vector Storage (Qdrant)

↓

Semantic Search

↓

Relevant Context

↓

Llama 3.2

↓

Generated Answer

↓

Streamlit Response

⸻

Technology Stack

Frontend

* Streamlit

Backend

* FastAPI

Workflow Orchestration

* Inngest

Vector Database

* Qdrant

Embedding Model

* nomic-embed-text (Ollama)

Language Model

* Llama 3.2 (Ollama)

Programming Language

* Python

PDF Processing

* LlamaIndex PDF Reader

Chunking

* SentenceSplitter

⸻

Project Structure

RAGProductionApp/
│
├── main.py
├── data_loader.py
├── vector_db.py
├── custom_types.py
├── streamlit_app.py
├── uploads/
├── .env
├── requirements
└── README.md

⸻

Module Responsibilities

main.py

Acts as the application entry point.

Responsibilities:

* Defines Inngest workflows.
* Handles PDF ingestion.
* Executes retrieval workflow.
* Generates final answers.
* Serves FastAPI application.

⸻

data_loader.py

Responsible for document preprocessing.

Responsibilities:

* Read PDF
* Extract text
* Split into chunks
* Generate embeddings

⸻

vector_db.py

Responsible for vector storage.

Responsibilities:

* Create collection
* Insert vectors
* Execute semantic similarity search
* Return retrieved contexts

⸻

streamlit_app.py

Provides the user interface.

Responsibilities:

* Upload PDFs
* Send events
* Poll workflow execution
* Display answers
* Display sources

⸻

Retrieval Pipeline

Step 1

User uploads PDF.

Step 2

Document is parsed.

Step 3

Text is divided into overlapping chunks.

Step 4

Each chunk is embedded using:

nomic-embed-text

Dimension:

768

Step 5

Embeddings are stored in Qdrant.

Payload includes:

* source
* text

⸻

Query Pipeline

User Question

↓

Generate Question Embedding

↓

Search Qdrant

↓

Top-K Retrieval

↓

Context Construction

↓

Prompt Assembly

↓

Llama 3.2

↓

Generated Answer

⸻

Why RAG?

Large Language Models cannot memorize every document.

Instead:

* Store documents externally.
* Retrieve only relevant information.
* Reduce hallucinations.
* Improve factual accuracy.
* Support private documents.

⸻

Embedding Model

Model:

nomic-embed-text

Advantages:

* Lightweight
* Local inference
* High-quality semantic embeddings
* Zero API cost

Embedding Dimension:

768

⸻

Vector Database

Qdrant stores:

Vector

Metadata

Metadata:

* source
* text

Distance Metric:

Cosine Similarity

⸻

Language Model

Model:

Llama 3.2

Purpose:

Generate answers using retrieved context.

Prompt Strategy:

System Prompt

↓

Retrieved Context

↓

User Question

↓

Generated Response

⸻

Design Decisions

Why FastAPI?

* High performance
* Async support
* Easy deployment

Why Streamlit?

* Rapid prototyping
* Simple UI
* Ideal for ML applications

Why Ollama?

* Local inference
* Offline execution
* No API billing

Why Qdrant?

* Fast vector search
* Easy integration
* Production-ready

Why Inngest?

* Event-driven workflows
* Retry support
* Better observability
* Separation of ingestion and querying

⸻

Current Limitations

* Single shared vector collection
* No metadata filtering during retrieval
* No page-number citations
* No hybrid keyword search
* No reranking model
* No conversational memory
* No authentication
* No persistent Docker volume configured by default

⸻

Future Improvements

* Metadata filtering
* Multi-document retrieval
* Persistent vector storage
* Streaming responses
* Hybrid search
* Cross-encoder reranking
* Conversation memory
* Agentic workflows
* Web search integration
* Image extraction from PDFs
* OCR support
* Citation with page numbers
* Evaluation metrics
* Docker Compose deployment
* Kubernetes deployment
* CI/CD pipeline
* Monitoring and logging
* Unit and integration tests

⸻

Learning Outcomes

This project demonstrates practical understanding of:

* Retrieval-Augmented Generation
* Semantic search
* Vector databases
* Embedding models
* Prompt engineering
* Event-driven architectures
* Local LLM deployment
* Backend API development
* AI system integration
* Production-oriented software design

⸻

Conclusion

This project implements a complete end-to-end local RAG pipeline that transforms unstructured PDF documents into an intelligent question-answering system. By combining local embedding generation, semantic retrieval, vector search, and local language model inference, it provides an efficient, privacy-preserving, and cost-effective architecture suitable for research, enterprise knowledge bases, and AI-powered educational applications. The modular design allows future evolution into a fully agentic AI system capable of retrieval, planning, reasoning, and tool use.
