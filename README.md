# NIMNVIDIA

**Project Overview**
- **Purpose:** Build an interactive document-questioning and vector-search demo that connects LLM workflows (via LangChain) to NVIDIA AI endpoints and other LLM providers, ingests PDFs and datasets, indexes embeddings with FAISS, and exposes a simple UI (Streamlit or Flask) for experimentation. Using the llama 70b instruct model and using NVIDIA NIM for inferencing.

**Key Features**
- **Document ingestion:** Load PDFs and text (via `pypdf`) for semantic search and QA.
- **Embeddings & Vector DB:** Create embeddings and store/retrieve vectors with `faiss-cpu` for efficient semantic retrieval.
- **LangChain orchestration:** Use `langchain` and community connectors to build retrieval-augmented generation (RAG) pipelines.
- **Multiple backends:** Support for OpenAI and NVIDIA AI endpoints (via `langchain_nvidia_ai_endpoints`).
- **Lightweight UI:** Quick demo apps available as `app.py` and `finalapp.py` (Streamlit or similar).

**Requirements**
- **Python packages:** See `requirements.txt` (notable packages: `openai`, `langchain`, `langchain_nvidia_ai_endpoints`, `faiss-cpu`, `streamlit`, `pypdf`, `python-dotenv`).
- **Environment:** macOS or Linux recommended, Python 3.9+.

**Environment Variables**
- Create a `.env` file or set env vars in your shell. Typical keys:
  - `OPENAI_API_KEY` — OpenAI API key (if used)
  - `NVIDIA_API_KEY` / `NVIDIA_API_URL` — credentials/endpoint for NVIDIA AI (if used)
  - Any other keys referenced in the app code (check `app.py` / `finalapp.py`).

**Quick Start**
1. Create a virtual environment and install deps:

   ```bash
   python -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt
   ```

2. Add credentials to `.env` or export them in your shell.

3. Run the demo app (Streamlit example):

   ```bash
   streamlit run app.py
   ```

4. Or run the alternate app:

   ```bash
   python finalapp.py
   ```

**Project Structure (high-level)**
- `app.py` — primary demo app (Streamlit or example runner).
- `finalapp.py` — alternate final/demo application.
- `requirements.txt` — Python dependencies.
- `us_census/` — dataset or helper code (project-specific data/tools).

**Notes & Next Steps**
- If you plan to use NVIDIA endpoints, verify the `langchain_nvidia_ai_endpoints` usage and set the correct endpoint and key.
- For production usage, swap `faiss-cpu` for a scalable vector store and secure all API keys.

**Contact / Attribution**
- Built as part of an ML/Ops Udemy course project. Use and extend freely for experimentation.
