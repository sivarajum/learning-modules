# RAG Guide

## Table of Contents
- [Introduction](#introduction)
- [Process](#process)
- [Improvements](#improvements)
- [Challenges](#challenges)

## Introduction
Retrieval-augmented generation (RAG) enhances large language models (LLMs) by incorporating information retrieval before generating responses. It allows LLMs to access additional data beyond training set, reducing hallucinations.

```mermaid
graph TD
    A[User Query] --> B[LLM with RAG]
    B --> C[Retrieve Relevant Docs]
    C --> D[Augment Prompt]
    D --> E[Generate Response]
```

## Process
RAG key stages: Convert data to embeddings stored in vector database. Retrieve most relevant documents for query. Feed retrieved info into LLM via prompt engineering. Generate output based on query and documents.

```mermaid
flowchart LR
    A[Data to Embeddings] --> B[Vector Database]
    B --> C[User Query]
    C --> D[Document Retrieval]
    D --> E[Prompt Augmentation]
    E --> F[LLM Generation]
    F --> G[Response]
```

## Improvements
Encoder: Dense/sparse vectors, dot products, ANN, Late Interactions, hybrid approaches. Retriever-centric: ICT, supervised optimization, reranking. Language model: Retro. Chunking: Fixed length, syntax-based, file format-based. Hybrid search. Evaluation: BEIR, Natural Questions.

```mermaid
mindmap
  root((Improvements))
    ::icon(fa fa-book)
    Encoder
      Dense Vectors
      Sparse Vectors
      Dot Products
      ANN
      Late Interactions
      Hybrid
    Retriever-centric
      ICT
      Supervised Optimization
      Reranking
    Language Model
      Retro
    Chunking
      Fixed Length
      Syntax-based
      File Format-based
    Hybrid Search
    Evaluation
      BEIR
      Natural Questions
```

## Challenges
Does not prevent hallucinations. May retrieve factually correct but misleading sources. Struggle with conflicting information. Does not eliminate retraining entirely.

```mermaid
stateDiagram-v2
    [*] --> Query
    Query --> Retrieval
    Retrieval --> Augmentation
    Augmentation --> Generation
    Generation --> Response
    Response --> [*]
    note right of Retrieval : May retrieve misleading sources
    note right of Generation : Hallucinations possible
```
