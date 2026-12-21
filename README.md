# RAG-LLMs | Research Paper Extractor

An AI learning project that uses retrieval-augmented generation (RAG) to extract structured information from uploaded research papers. The Streamlit interface lets you preview a PDF, provide your own Gemini API key and generate a table of the paper's details with supporting excerpts and explanations.

## What it extracts

- Paper title
- Research summary
- Publication year
- Authors
- Supporting text from the retrieved document and a short explanation for each field

## How it works

```mermaid
flowchart LR
    A[Upload PDF] --> B[Extract text with PyPDF]
    B --> C[Split into overlapping chunks]
    C --> D[Gemini embeddings]
    D --> E[(Chroma vector store)]
    E --> F[Similarity retrieval]
    F --> G[Gemini LLM + Pydantic schema]
    G --> H[Structured results in Streamlit]
```

The app splits text into chunks of 1,500 characters with 200 characters of overlap. Chroma stores the 768-dimensional embeddings and retrieves relevant chunks. A LangChain pipeline sends the retrieved context to Gemini and validates the response with a Pydantic schema before presenting it in a pandas table.

## Technology stack

| Component | Technology |
| --- | --- |
| Interface | Streamlit |
| PDF extraction | PyPDF / LangChain PyPDFLoader |
| RAG pipeline | LangChain |
| Embeddings | Google Gemini (`gemini-embedding-2-preview`) |
| Generation | Google Gemini (`gemini-3.5-flash-lite`) |
| Vector database | Chroma |
| Structured output | Pydantic and pandas |

## Getting started

### Prerequisites

- Python 3.14 (developed with Python 3.14.7)
- Internet access for the Gemini API
- A Google AI Studio API key from https://aistudio.google.com/apikey with access to the models configured in `app/functions.py`

Clone the repository and enter the project root:

```bash
git clone https://github.com/kittechAI/rag_llms.git
cd rag_llms
```

### Windows (PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r app\requirements.txt
.\.venv\Scripts\python.exe -m streamlit run app\streamlit_app.py
```

### macOS / Linux

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r app/requirements.txt
.venv/bin/python -m streamlit run app/streamlit_app.py
```

Run the commands from the repository root. Open the local URL printed by Streamlit (typically http://localhost:8501).

### Using the app

1. Enter your Gemini API key in the password field.
2. Upload a research paper in PDF format. The app extracts text and builds a local Chroma index.
3. Wait for the **Input Processed** message. Click **Generate table**.
4. Review the extracted fields and compare the supporting excerpts against the original paper.

The app uses the key you enter in the interface. Do not commit keys or place them in source code. Preview models and quota availability may change; if a model is unavailable for your key, update the corresponding model identifier in `app/functions.py` to a compatible Gemini model. Rebuild the local vector store if you change the embedding model or dimensions.

### Optional: explore the learning notebook

`data_extraction_llms.ipynb` documents the original experiments with PDF parsing, embedding similarity, retrieval, prompt templates and structured output. Its saved execution outputs have been cleared for public sharing.

Install the notebook dependencies in the same environment:

```bash
python -m pip install -r app/requirements.txt
python -m pip install -r requirements-notebook.txt
python -m jupyter notebook
```

Use the notebook environment's Python executable if you have not activated the virtual environment. Select the corresponding kernel, copy a paper you have permission to use into `data/`, and change the PDF path in the notebook if necessary. Copy `.env.example` to `.env` and set `GOOGLE_API_KEY` locally. Never share `.env` or notebook outputs that expose API keys, document text or private data.

## Project structure

```text
rag_llms/
├── app/
│   ├── streamlit_app.py         # Upload, PDF preview and results UI
│   ├── functions.py             # PDF extraction, chunking, vector store, RAG
│   └── requirements.txt        # App dependencies
├── data_extraction_llms.ipynb   # RAG learning notebook
├── requirements-notebook.txt    # Optional notebook dependencies
├── .env.example                 # Local notebook configuration template
├── .gitignore                   # Excludes sensitive and generated files
└── README.md
```

The local `db/` folder and notebook vector-store folders are generated at runtime. Research PDFs, data exports, virtual environments, caches, API keys and the original notebook's output-bearing backup are intentionally not distributed.

## Limitations and responsible use

- This app extracts embedded PDF text; it is not an OCR app for scanned image-only PDFs.
- RAG retrieves selected text chunks rather than necessarily reading the whole document for each query. Outputs and excerpts can be incomplete or incorrect; verify them against the paper.
- Text is sent to Google's Gemini service for embedding and generation. Only upload documents you have permission to process and share with that provider. Local Chroma databases also retain extracted text and embeddings; treat them as sensitive.
- The project is intended for learning and local experimentation, not a production multi-user service. API requests may incur usage charges, and provider limits apply.

## Learning objectives

This is the first project in my AI learning portfolio, exploring document ingestion, embeddings, vector search, prompt engineering, structured LLM output, and a usable interface for research workflows.

Ideas for future exploration: OCR, page-level citations, evaluation against ground-truth metadata, configurable models, and batch extraction.
