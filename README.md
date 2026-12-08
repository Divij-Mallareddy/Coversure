# CoverSure – Insurance Policy RAG Chatbot

A document-based chatbot that answers natural-language questions about insurance policy documents using Retrieval-Augmented Generation (RAG). Instead of searching through long policy PDFs by hand, you ask a question and get an answer grounded in the relevant passages of the policy.

> Built during my Data Analyst internship at CoverSure (March – May 2026).

## Features

- **Question answering over policy documents**: ask about coverage, exclusions, claims and terms in plain language
- **RAG pipeline**: documents are split into chunks, embedded, and retrieved by semantic similarity before the LLM answers
- **Semantic search**: fast, relevant retrieval based on meaning rather than keyword matching
- **Local LLM**: answers generated with LLaMA 3
- **Automated data processing**: Python scripts that clean and prepare policy data, reducing manual effort
- **EDA and reporting**: exploratory analysis, visualisations and data-quality checks (anomaly detection, dataset consistency)

## How it works

```
Policy documents
      │
      ▼
 Text extraction & chunking
      │
      ▼
 Embeddings (sentence-transformers)
      │
      ▼
 Vector index  ──────────────┐
                             │  top-k relevant chunks
 User question ─► embedding ─┘
                             │
                             ▼
              LLaMA 3 (question + retrieved context)
                             │
                             ▼
                  Answer grounded in the policy
```

## Tech stack

| Area | Tools |
|---|---|
| Language | Python |
| LLM | LLaMA 3 |
| Embeddings | sentence-transformers |
| Retrieval | Semantic search over a vector index (e.g. FAISS) |
| Data & analysis | Pandas, NumPy, Matplotlib/Seaborn |

<!-- Edit this table to match exactly what the project uses (e.g. LangChain, Ollama, FastAPI/Flask). -->

## Getting started

### Prerequisites

- Python 3.10+
- A way to run LLaMA 3 locally (e.g. Ollama) or access to a hosted endpoint

### Installation

```bash
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### Usage

1. Put your policy documents in the `data/` folder.
2. Build the index:
   ```bash
   python build_index.py
   ```
3. Ask a question:
   ```bash
   python app.py
   ```

<!-- Replace the script names above with your real entry points. -->

## Example

```
Q: Is water damage from a burst pipe covered?
A: Based on Section 4.2 of the policy, ... (answer grounded in retrieved passages)
```

<!-- Add a real example and, ideally, a screenshot or short GIF. Use sample or anonymised documents only. -->

## Project structure

```
.
├── data/              # Policy documents (sample/anonymised only)
├── src/
│   ├── ingest.py      # Loading, cleaning, chunking
│   ├── embed.py       # Embedding generation
│   ├── retrieve.py    # Semantic search
│   └── chat.py        # Prompting LLaMA 3 with retrieved context
├── notebooks/         # EDA and visualisations
├── requirements.txt
└── README.md
```

<!-- Adjust to match your actual folder layout. -->

## What I learned

- Designing and tuning a RAG pipeline: chunking strategy, embedding choice, retrieval quality
- Optimising semantic search for speed and relevance
- Automating data workflows and keeping data quality consistent

## Future improvements

- Show source citations (document and page) with every answer
- Evaluation set to measure retrieval and answer quality
- Web interface for uploading policies and chatting

## Author

**Divij Reddy**: AI/ML Developer, M.Sc. Computer Science for Digital Media at Bauhaus-Universität Weimar
[LinkedIn](https://www.linkedin.com/in/mallareddy-divijreddy-10008715a/)
