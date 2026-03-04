# DeepSolve System Architecture & Module Guide 🛠️

**A Deep Dive into the Components of the DeepSolve Graph-Augmented RAG System**

---

## 📚 Table of Contents

1.  [Overview](#overview)
2.  [Module 1: Ingestion & Text Extraction (Grobid)](#module-1-ingestion--text-extraction-grobid)
3.  [Module 2: Citation Graph Construction](#module-2-citation-graph-construction)
4.  [Module 3: Semantic Indexing (Qdrant & Embeddings)](#module-3-semantic-indexing-qdrant--embeddings)
5.  [Module 4: The Reasoning Engine (Multi-Hop RAG)](#module-4-the-reasoning-engine-multi-hop-rag)
6.  [Database Schema](#database-schema)
7.  [Workflow Diagram](#workflow-diagram)

---

## 🔍 Overview

This document provides a technical deep-dive into **DeepSolve**, explaining the "Why" and "How" of every major component. DeepSolve is built to solve the **"Lost in the Middle"** and **"Hallucination"** problems common in scientific LLM applications by anchoring generation in a structured **Citation Graph**.

While standard RAG systems retrieve documents based purely on text similarity, DeepSolve models the scientific literature as it truly exists: a network of interconnected ideas, where one paper references another to support, refute, or extend a claim.

---

## 🏗️ Module 1: Ingestion & Text Extraction (Grobid)

### What it does
This module is responsible for turning "unstructured" PDF binaries into "structured" XML/TEI data. It doesn't just read words; it recognizes the semantic role of each block of text.

### The Problem with Standard Tools
Tools like `pypdf` or `pdfplumber` see a PDF as a bag of text boxes. They often mix headers, footers, and side-notes into the main body text, and they destroy the link between a citation marker `[12]` and the bibliography entry at the end of the file.

### Our Solution: Grobid
We employ **Grobid**, a machine learning library trained on millions of scientific papers.

-   **File:** `Extractor/TextExtraction.py`
-   **Process:**
    1.  PDFs are sent to the local Grobid server (running via Docker).
    2.  Grobid returns a TEI-XML file (Text Encoding Initiative format).
    3.  **Key Extraction:** We specifically parse out:
        -   **Metadata:** Title, Authors, Abstract, DOI, Publication Date.
        -   **Body Text:** Segmented by section (Introduction, Methods, Results, Discussion).
        -   **Ref Markers:** We identify exactly where citation `[X]` occurs in the text.
        -   **Bibliography:** We extract the full list of references and map `[X]` to the actual paper title.

### Scripts Breakdown
-   `Extractor/TextExtraction.py`: Interfaces with Grobid API.
-   `Extractor/SeparateContentReferences.py`: Splits the raw XML into two streams: the narrative text and the bibliography list.
-   `Extractor/convert_into_text.py`: Cleans the XML tags to produce human-readable text blocks, while keeping metadata attached.

---

## 🕸️ Module 2: Citation Graph Construction

### What it does
This module builds the "Connective Tissue" of the system. It takes the isolated lists of references from each paper and weaves them into a single, unified directed graph in PostgreSQL.

### How it Works
1.  **Normalization:** A major challenge is that Paper A might cite "J. Doe, *Deep Learning*, 2020" while Paper B cites "Doe, *Deep Learning* (2020)". The system uses fuzzy string matching and DOI resolution to recognize these are the same paper.
2.  **Node Creation:** Each unique paper becomes a Node in the database.
3.  **Edge Creation:** Every time Paper A cites Paper B, a directed edge (A -> B) is created.

### Why this matters
This graph allows the LLM to perform **"Citation Chasing"**:
-   *Forward Chaining:* "Who cited this foundational paper? How has the method been improved since?"
-   *Backward Chaining:* "This paper claims X and cites Y. Let's retrieve Y to verify if it actually supports claim X."

### Scripts Breakdown
-   `Extractor/load_to_postgres.py`: The heavy lifter. It reads the clean structure JSONs and populates the `papers`, `references`, and `citations` tables in Postgres.
-   `Extractor/citation_graph.py`: Contains the logic for traversing this graph (finding parents, children, and siblings of a paper).

---

## 🧠 Module 3: Semantic Indexing (Qdrant & Embeddings)

### What it does
This module creates the "Semantic Memory" of the system. It converts text into mathematical vectors so that we can search by *meaning* rather than just keywords.

### The Chunking Strategy
We don't just chop text every 500 words. We use **Structural Chunking**:
-   Chunks respect paragraph boundaries.
-   Chunks retain their context (e.g., "This paragraph belongs to the *Results* section of *Paper XYZ*").
-   **Windowing:** We use sliding windows with overlap to ensure no context is lost at the boundaries.

### Hybrid Search (The "Secret Sauce")
DeepSolve uses **Reciprocal Rank Fusion (RRF)** to combine two search algorithms:
1.  **Dense Retrieval (Qdrant):** Uses embeddings (e.g., `text-embedding-3-small`). Great for synonyms and concepts. (e.g., "tumor growth" matches "cancer progression").
2.  **Sparse Retrieval (BM25):** Uses classic TF-IDF variants. Great for specific acronyms, author names, or chemical formulas that embeddings might miss.

### Scripts Breakdown
-   `Extractor/chunking.py`: Handles the intelligent splitting of text.
-   `Extractor/generate_vectors.py`: Runs the chunks through the embedding model and upserts them into the Qdrant vector database.
-   `Extractor/bm25_search.py`: Manages the keyword index for precise lexical matching.

---

## 🤖 Module 4: The Reasoning Engine (Multi-Hop RAG)

### What it does
This is the "Brain" of DeepSolve. It orchestrates the entire research process using an LLM (Large Language Model) as a reasoning agent.

### The Agentic Workflow
Instead of a simple "Search -> Answer" loop, the system simulates a research methodology:

1.  **Decomposition:** The query is analyzed.
    *   *User:* "Compare the error rates of ResNet and ViT on ImageNet."
    *   *Agent:* "Step 1: Find ResNet ImageNet error. Step 2: Find ViT ImageNet error. Step 3: Compare."
    
2.  **Planning & Navigation:**
    -   The agent decides *where* to look. It starts with a keyword search.
    -   It reads an abstract. It notices a relevant citation.
    -   It instructs the system: *"Traverse edge #42 and retrieve the abstract of the cited paper."*
    
3.  **Evidence Extraction & synthesis:**
    -   Extracted facts are stored in a temporary "Short-term Memory".
    -   The agent synthesizes these facts into a coherent narrative.
    -   **Strict Constraint:** The system prompt forbids adding outside information. If the papers don't mention the error rate, the agent must report "Not found in available literature."

### Scripts Breakdown
-   `multihop_rag.py`: The main entry point. Initializes the agent loop.
-   `RAG.py`: Handles the low-level interactions with the LLM API and context management.

---

## 🗄️ Database Schema

### PostgreSQL (Relational Store)
-   **`papers`**: `id`, `title`, `abstract`, `authors`, `publication_date`, `doi`, `path_to_file`
-   **`references`**: `id`, `paper_id`, `raw_text`, `normalized_title`
-   **`citations`**: `source_paper_id`, `target_paper_id` (The graph edges)
-   **`chunks`**: `id`, `paper_id`, `text_content`, `section_header`, `page_number`

### Qdrant (Vector Store)
-   **Collection `research_papers`**:
    -   **Payload:** `{ "paper_id": 123, "section": "Methods", "text": "..." }`
    -   **Vector:** `[0.012, -0.98, ...]` (1536 dimensions for OpenAI small)

---
