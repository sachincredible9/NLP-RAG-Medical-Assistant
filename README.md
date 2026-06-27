# Medical Assistant: AI-Powered Healthcare Knowledge System 🩺💡

Welcome to the **Medical Assistant NLP RAG Project**! This project is an advanced AI solution designed to revolutionize healthcare decision-making by streamlining access to vast medical knowledge.

## 🚀 Overview

The healthcare industry faces immense challenges in managing massive volumes of medical data while delivering accurate and timely diagnoses. Information overload often hinders efficiency, especially in fast-paced or emergency environments where access to comprehensive, reliable, and up-to-date knowledge is critical.

This project tackles this challenge by developing a **Retrieval-Augmented Generation (RAG)** pipeline. It utilizes **renowned medical manuals (Merck Manuals)** to provide healthcare professionals with trusted, synthesized, and actionable medical information instantly.

## 🌟 Key Features

- **Diagnostic Assistance:** Instantly retrieve common symptoms, causes, and treatments for complex disorders.
- **Critical Care Protocols:** Get immediate access to life-saving management steps (e.g., sepsis protocols).
- **Drug Information:** Access comprehensive insights into medications, alternatives, and treatments.
- **Treatment Plans:** Detailed first-line options and alternatives for various conditions.
- **Robust Evaluation System:** Implements an **LLM-as-a-Judge** framework to meticulously evaluate AI responses for **Groundedness** and **Relevance**, ensuring that the clinical assistant is both highly accurate and perfectly aligned with the medical context.

## 🛠️ Tech Stack & Architecture

### System Architecture

```mermaid
graph TD
    A["Medical PDFs / Manuals"]
    B("Document Chunks")
    C[("ChromaDB Vector Store")]
    D["User Query"]
    E("Query Embedding")
    F["Context Builder"]
    G{"Mistral-7B LLM"}
    H["Final AI Response"]
    I{"Evaluation System"}
    J["Groundedness & Relevance Metrics"]

    A -->|"PyMuPDF & Text Splitter"| B
    B -->|"Sentence Transformers"| C
    D -->|"Sentence Transformers"| E
    E -->|"Similarity Search"| C
    C -->|"Top-k Relevant Chunks"| F
    D --> F
    F -->|"Prompt Template"| G
    G -->|"Generates Answer"| H
    H -->|"Input to LLM Judge"| I
    I -->|"Scores 1-5"| J
```

### Technologies Used

- **Large Language Model (LLM):** Mistral-7B (quantized via `llama-cpp-python` for local efficiency)
- **Frameworks:** LangChain, HuggingFace
- **Vector Database:** ChromaDB
- **Embeddings:** Sentence-Transformers
- **Data Processing:** PyMuPDF (for parsing massive medical PDF manuals), RecursiveCharacterTextSplitter

## 📊 Evaluation & Performance

A core component of this project is the objective evaluation of the AI. Responses from a vanilla LLM are directly compared against the RAG-enabled LLM. 
The system uses automated prompt-engineering rubrics to score:
1. **Groundedness**: Preventing hallucinations by ensuring all facts stem strictly from the provided Merck Manual context.
2. **Relevance**: Guaranteeing the assistant directly and fully addresses the clinical question.

## 📈 Impact

By standardizing care practices and providing a centralized knowledge platform, this AI prototype demonstrates significant potential to improve patient outcomes, enhance operational efficiency, and empower healthcare providers to make informed decisions faster.

---
*Created as a comprehensive exploration of NLP and RAG applied to high-stakes domains.*
