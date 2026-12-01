# PDF RAG Chatbot

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python) ![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit) ![LangChain](https://img.shields.io/badge/Framework-LangChain-1C3C3C) ![FAISS](https://img.shields.io/badge/Retrieval-FAISS-success)

A document question-answering app that lets users upload a PDF and ask questions about its contents. It combines **Streamlit**, **LangChain**, **Groq-hosted LLM inference**, **Sentence Transformers embeddings** and **FAISS vector search**.

## Features
- Upload PDF documents.
- Extract and split document text.
- Embed text chunks and index them in FAISS.
- Retrieve relevant context for a question.
- Generate a context-aware response through Groq.
- Conversational retrieval as implemented in the app.

## RAG architecture

```mermaid
flowchart TD
 PDF[Uploaded PDF] --> LOAD[PDF text extraction]
 LOAD --> CHUNK[Text splitting]
 CHUNK --> EMBED[Sentence Transformer embeddings]
 EMBED --> INDEX[FAISS index]
 Q[User question] --> QE[Embed query]
 QE --> RET[Similarity retrieval]
 INDEX --> RET
 RET --> CTX[Retrieved context]
 Q --> LLM[Groq language model]
 CTX --> LLM
 LLM --> ANS[Answer in Streamlit]
```

## Technology stack
| Component | Responsibility |
|---|---|
| Python | Application logic |
| Streamlit | Upload and chat UI |
| LangChain / PyPDFLoader | Document loading and retrieval orchestration |
| Sentence Transformers | Embeddings |
| FAISS | Vector similarity search |
| Groq | LLM inference |

## Requirements
Python 3 compatible with package versions, Groq API key and internet access for model/API calls. Text-based PDFs are recommended; scanned PDFs may need OCR.

## Installation
```bash
git clone https://github.com/M-Abdullah-Shahzad/rag-pdf-chatbot.git
cd rag-pdf-chatbot
python -m venv .venv
```

Activate:

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

```bash
# macOS/Linux
source .venv/bin/activate
```

Install:

```bash
python -m pip install -r requirements.txt
```

## Configure and run
Set the API-key variable expected by `app.py`. If the source expects `GROQ_API_KEY`, configure it as follows:

```powershell
$env:GROQ_API_KEY="your_groq_api_key"
```

```bash
export GROQ_API_KEY="your_groq_api_key"
```

Then launch:

```bash
streamlit run app.py
```

Open the local Streamlit URL (normally `http://localhost:8501`), upload a PDF and ask a question grounded in that document. Never commit API keys or populated `.env` files.

## Validation / test cases
No automated test suite is documented at the repository root. Suggested manual checks:

| Test case | Expected result |
|---|---|
| Start app | Streamlit UI loads |
| Upload valid PDF | Text extraction and indexing complete |
| Upload corrupt/unsupported PDF | Clear validation error |
| Ask in-document question | Relevant passages are retrieved and inform the answer |
| Ask unrelated question | App does not present unsupported content as document fact |
| Missing API key | Clear configuration error without secret leakage |
| Large PDF | Usable progress/error feedback |

These are proposed scenarios, not executed test results.

## RAG quality, security and limitations
Chunk size, overlap and retrieval settings affect quality. Similarity search can miss relevant passages; model answers can hallucinate. Add page-level citations and inspect retrieved chunks for high-stakes use. Do not upload confidential documents to an external provider unless authorized.

## Future work
Add source citations, OCR for scanned PDFs, retrieval tests, dependency pinning and configurable chunking.

## License
No license is declared.
