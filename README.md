# AI-Powered RAG Chatbot using Databricks
Project Overview

This project is an AI-powered RAG chatbot built using Databricks Apps, Unity Catalog Volumes, and Databricks Vector Search.

The application allows users to interact with PDF documents through natural language questions. Instead of relying only on the LLM's pre-trained knowledge, the chatbot retrieves relevant information from uploaded documents and uses that context to generate more accurate and relevant responses.

The goal is to build a document-based question-answering system that makes information retrieval faster, easier, and more intelligent.

Architecture

PDF Documents → Unity Catalog Volume → Document Processing → Text Chunking → Embeddings → Delta Table → Vector Search → LLM → Chatbot Response


Key Features

- PDF-Based Question Answering: Ask questions about uploaded PDF documents.

- Retrieval-Augmented Generation (RAG): Retrieves relevant document content before generating answers.

- Databricks Vector Search: Performs semantic similarity search to identify relevant document chunks.

- Unity Catalog Integration: Uses Unity Catalog for managing and accessing data assets.

- Databricks Apps: Provides an interactive interface for users to communicate with the chatbot.

- Context-Aware Responses: Generates answers based on retrieved document information.


Technology Stack

Technology                      Purpose

Python                          Application and backend development

Databricks Apps                 Chatbot application hosting

Databricks Vector Search        Semantic document retrieval

Unity Catalog                   Data and access governance

Unity Catalog Volumes           PDF document storage

Delta Lake                      Structured document and chunk storage

LLM                             Natural language response generation

Embeddings                      Convert text into vector representations


Project Workflow

- Document Upload: PDF documents are stored in Unity Catalog Volumes.

- Text Extraction: Extract textual content from PDF documents.

- Text Chunking: Split extracted text into smaller chunks for efficient retrieval.

- Embedding Generation: Convert text chunks into vector embeddings.

- Data Storage: Store processed chunks and associated metadata in a Delta table.

- Vector Indexing: Make document embeddings searchable through Databricks Vector Search.

- User Query: Users submit natural language questions through the Databricks App.

- Context Retrieval: Relevant document chunks are retrieved using semantic similarity search.

- Response Generation: The LLM generates a response using the retrieved context.



Future Enhancements

- Incremental PDF ingestion for newly uploaded documents.

- Automated document processing and indexing.

- Support for multiple document formats.

- Source document references in chatbot responses.

- Improved conversation memory and chat history.

- Document-level access control.


Project Objective

To develop a scalable, document-grounded AI assistant using the Databricks ecosystem that enables users to search, understand, and retrieve information from PDF documents using natural language.

Author

Mohit Taneja

GitHub Profile
