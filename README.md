# AI Document Scanner using Agentic AI, MCP, OpenAI and RAG

A Streamlit document assistant that indexes PDF, DOCX, TXT, CSV and Excel files, then answers questions using an OpenAI agent connected to local MCP tools.

## Requirements
- Python 3.11 recommended
- OpenAI API key with API billing/credits enabled
- Internet connection for OpenAI API calls and first-time package installation

## Setup (Windows PowerShell)
```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
copy .env.example .env
```
Open `.env` and replace the placeholder with your OpenAI API key. Never share or upload `.env`.

## Run
```powershell
streamlit run app.py
```
Upload documents in the sidebar, click **Scan and index documents**, then ask questions in the chat.

## MCP Inspector (optional)
The MCP server can also be inspected independently:
```powershell
npx -y @modelcontextprotocol/inspector
```
Configure the inspector to launch `python document_tools.py` using stdio.

## How it works
1. `rag_engine.py` extracts text, splits it into overlapping chunks, embeds chunks with OpenAI embeddings and stores them in FAISS.
2. `document_tools.py` exposes RAG search, indexed-file listing and tabular-file inspection as MCP tools.
3. `agent_runner.py` starts the MCP server over stdio and connects an OpenAI Agents SDK agent to its tools.
4. `app.py` provides the Streamlit upload and chat interface.

## Important notes
- The initial version stores one local FAISS index at `vector_db/`; rescanning replaces that index.
- The tabular MCP tool expects CSV/Excel files in an `uploads/` folder. For this starter build, copy files there before using that tool, or extend the upload flow to persist them. RAG search works from the in-memory uploaded file content already indexed.
- Scanned/image-only PDFs need OCR; this starter handles text-based PDFs. Add OCR (for example, Tesseract) for scanned pages.
- Password-protect and restrict access before deploying. Do not expose the local MCP server or API key publicly.
- Excel/CSV preview is provided to the agent; for exact arithmetic on large sheets, extend the tool with explicit validated operations (sum, mean, filters) rather than relying on an LLM to calculate from a preview.
