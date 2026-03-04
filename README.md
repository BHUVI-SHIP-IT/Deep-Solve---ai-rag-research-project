# DeepSolve 📚🔍

**Graph-Augmented Multi-Hop Reasoning Engine for Scientific Literature**

---

## 📖 Introduction

**DeepSolve** is an advanced Retrieval-Augmented Generation (RAG) system designed specifically for the deep exploration and analysis of scientific literature. Unlike traditional RAG systems that treat documents as isolated chunks of text, DeepSolve understands the structure of research papers and the web of citations that connects them.

This system ingests PDF research papers, parses their structure (sections, references, citations) using Grobid, and builds a **Citation Graph**. This graph allows the system to "read" papers like a human researcher: verifying claims by checking references, exploring cited works for deeper context, and synthesizing answers from a connected body of knowledge.

## 🚀 Why Use DeepSolve?

In the era of information overload, researchers face significant challenges:
- **Volume:** Too many papers to read.
- **Verification:** Difficulty in verifying claims against their original sources.
- **Synthesis:** Answering complex questions requires connecting dots across multiple papers.

**DeepSolve solves this by:**
- **Automating Extraction:** extracting clean text and structured data from PDFs.
- **Enabling Complex Queries:** "What do recent papers say about the limitations of Transformer models in low-resource settings?"
- **Reducing Hallucinations:** Strictly constraining the LLM to answer using *only* the retrieved evidence.
- **Traceability:** Every sentence in the answer can be traced back to a specific chunk in a specific paper.

## ⚙️ How It Works

The system operates in a pipeline:

## 💻 Technical Architecture & Stack

DeepSolve is built on a modular, robust architecture designed for scientific rigor. The system breaks away from standard RAG pipelines by integrating structural awareness (Graph) with semantic understanding (Vectors).

### 1. The "Eyes": Intelligent PDF Parsing (Grobid)
Scientific papers are not simple text documents—they are highly structured with columns, floats, footnotes, and complex reference schemas. Standard PDF extractors (like PyPDF2) often fail to distinguish between main text and metadata, leading to "garbage in, garbage out."

**Why Grobid?**
We use **Grobid (GeneRation Of BIbliographic Data)**, a machine learning library for extracting, parsing, and restructuring raw documents.
- **Section Segmentation:** It accurately splits papers into Abstract, Introduction, Methods, Results, and Discussion.
- **Citation Resolution:** It parses inline citations (e.g., `[12]`) and links them to their full bibliographic entry, enabling the construction of our Citation Graph.
- **Robustness:** Handles multi-column layouts and side-notes that confuse rule-based extractors.

### 2. The "Memory": Hybrid Storage (Qdrant + PostgreSQL)
DeepSolve employs a dual-memory system to handle both semantic meaning and structural relationships.

**A. Vector Store: Qdrant**
- **Purpose:** Stores high-dimensional embeddings of text chunks.
- **Why Qdrant?** It is a high-performance vector search engine written in Rust. It supports filtering and hybrid search out of the box. We use state-of-the-art embedding models (like OpenAI's `text-embedding-3-small` or HuggingFace alternatives) to capture the *meaning* of text, allowing the system to find relevant information even if the wording is different.

**B. Graph Store: PostgreSQL**
- **Purpose:** Stores the "Ground Truth" metadata and the relational Citation Graph.
- **Why Postgres?** While vectors are great for similarity, they struggle with strict relationships. We model papers as **Nodes** and citations as **Directed Edges**. This allows the system to execute graph queries like "Find all papers that refute the claims in Paper X" or "Find the foundational paper that introduced this concept." This topological understanding is impossible with vector search alone.

### 3. The "Brain": Multi-Hop Reasoning Agent
Standard RAG systems are often "single-shot": Query -> Retrieval -> Answer. DeepSolve implements an **Agentic Workflow** driven by Large Language Models (LLMs) like Llama 3 or GPT-4.

- **Query Decomposition:** The agent breaks complex questions (e.g., "How does the performance of Transformers compare to RNNs in low-resource settings?") into atomic sub-questions ("What is Transformer performance?", "What is RNN performance?", "What is a low-resource setting?", "Compare.").
- **Iterative Planning:** The agent plans a research path. It might fetch a survey paper, read its references, and then recursively fetch those referenced papers. This mimics the workflow of a human researcher.
- **Evidence-Bound Generation:** We utilize a system prompt that enforces strict adherence to retrieved context (`You are an evidence-bound scientific assistant`). This constrains the model to generate answers *only* from the evidence, significantly reducing hallucinations.

### 4. Search Strategy: Hybrid Retrieval (BM25 + Semantic)
Retrieval is the backbone of any RAG system. Relying solely on one method often leads to blind spots.

- **Semantic Search (Vectors):** Good for concepts (e.g., query "machine learning" finds "artificial intelligence").
- **Keyword Search (BM25):** Good for specifics (e.g., query "GPT-4" finds exactly "GPT-4", not just "large language model").
- **Reciprocal Rank Fusion (RRF):** DeepSolve combines these two signals. A result is ranked higher if it appears in both vector search (conceptually relevant) and keyword search (term-exact).

## 🌟 Uniqueness & Novelty

### Why is DeepSolve different?

1.  **Citation-Aware Navigation (Topological RAG):**
    Most RAG systems are "flat"—they treat all chunks as equal. DeepSolve is "topological." It understands that Paper A is a *parent* of Paper B. When reading Paper A, if it finds a claim supported by Paper B, it can traverse the graph to retrieve the exact context from Paper B. This creates a chain of evidence that spans across multiple documents.

2.  **Automated Knowledge Graph Construction:**
    Building a Knowledge Graph (KG) is usually a manual, labor-intensive process. DeepSolve automates this entirely. By simply dropping PDFs into a folder, the system parses, links, and indexes them into a navigable graph without human intervention.

3.  **Traceability & Trust:**
    In scientific research, trust is paramount. Every sentence generated by DeepSolve can be traced back to a specific chunk in a specific paper. The "Evidence Only" constraint ensures that the system admits ignorance rather than fabricating plausible-sounding falsehoods.

## 🛠️ Installation & Setup

### Prerequisites

- Docker & Docker Compose
- Python 3.9+

### 1. Start Support Services

Run the following Docker containers to spin up the database, vector store, and parser:

```bash
# PostgreSQL (Metadata & Graph)
docker run -d --name postgres_research -e POSTGRES_DB=research_papers -e POSTGRES_USER=postgres -e POSTGRES_PASSWORD=password -p 5433:5432 postgres:15

# Qdrant (Vector Database)
docker run -d --name qdrant_research -p 6333:6333 -p 6334:6334 -v qdrant_storage:/qdrant/storage qdrant/qdrant:latest

# Grobid (PDF Parsing)
docker run -d --name grobid -p 8070:8070 -p 8071:8071 lfoppiano/grobid:0.8.0
```

### 2. Install Python Dependencies

```bash
pip install -r requirements_db.txt
# Additional requirements for extraction/parsing if needed
pip install beautifulsoup4 lxml networkx
```

### 3. Environment Configuration

Create a `.env` file or set environment variables:

```env
# Database
PGHOST=localhost
PGPORT=5433
PGDATABASE=research_papers
PGUSER=postgres
PGPASSWORD=password

# Qdrant
QDRANT_HOST=localhost
QDRANT_PORT=6333
QDRANT_COLLECTION=research_papers

# LLM Provider (OpenRouter/OpenAI)
LLM_BASE_URL=https://openrouter.ai/api/v1
LLM_API_KEY=your_api_key_here
LLM_MODEL=meta-llama/Llama-3.3-70B-Instruct
```

## 🏃 Usage Pipeline

The system is designed to correct and process papers in stages. Run the scripts in the `Extractor/` directory in this order:

1.  **Ingestion:** Place your PDFs in the `Research Papers/` folder.
2.  **Extraction Pipeline:**
    ```bash
    # Extract text from PDFs using Grobid
    python Extractor/TextExtraction.py
    
    # Separate content from references
    python Extractor/SeparateContentReferences.py
    
    # Convert extracted XML/TEI to clean text
    python Extractor/convert_into_text.py
    
    # Structure data into JSON for loading
    python Extractor/convert_into_json.py
    
    # Chunk text for embedding
    python Extractor/chunking.py
    
    # Load chunks into Postgres & Build Graph
    python Extractor/load_to_postgres.py
    
    # Generate embeddings and push to Qdrant
    python Extractor/generate_vectors.py
    ```
3.  **Run the Reasoning Engine:**
    ```bash
    python multihop_rag.py --query "Your complex scientific question here"
    ```

---
*Built with ❤️ for Science.*
