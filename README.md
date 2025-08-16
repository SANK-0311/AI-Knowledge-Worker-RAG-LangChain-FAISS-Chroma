

# AI Knowledge Worker — LLM + RAG + Agents + Eval

A practical starter project for building a “knowledge worker” assistant that can **answer questions over your documents, draft content, summarize files, and cite sources**. It combines Retrieval‑Augmented Generation (RAG), optional tool use, lightweight evaluation, and a simple demo UI — all driven from notebooks or small scripts.

## What you can build with this
- Ask natural‑language questions over your PDFs/Markdown/TXT and get **grounded answers with citations**
- Summarize long documents or collections into **executive summaries** and **action items**
- Draft emails/notes/proposals using your own knowledge base as context
- (Optional) Add tools like web search or calendar/email hooks later

## Features
- **Multi‑provider LLMs**: OpenAI / Anthropic / Gemini (use any subset you have keys for)
- **RAG pipeline**: loaders → chunking → embeddings → FAISS/Index → retrieval → LLM answer with citations
- **Structured outputs**: JSON/Markdown (enforceable formats for downstream use)
- **Evaluation**: tiny regression set + (optional) RAG metrics
- **UI & scripts**: Gradio demo app and minimal CLIs for indexing and querying
- **Safe by default**: no secrets committed; large artifacts and raw data ignored

## Repository structure (recommended)
```
notebooks/
  1_data_ingest.ipynb        # load/clean docs (PDF/TXT/MD), chunking
  2_index_build.ipynb        # embeddings + FAISS / persisted index
  3_query_basics.ipynb       # simple retrieval → answer + citations
  4_tools_and_agents.ipynb   # optional: tool use, routing, functions
  5_eval.ipynb               # tiny QA eval / RAG metrics
  6_ui_demo.ipynb            # quick Gradio chat over RAG

scripts/
  build_index.py             # CLI: ingest knowledge-base → indexes/
  query.py                   # CLI: ask a question from terminal
  serve.py                   # CLI: run Gradio demo locally

knowledge-base/
  README.md                  # what to put here + guidelines
  samples/                   # a couple of tiny example docs (ok to commit)

indexes/                     # persisted vector store (git-ignored)
data/                        # optional raw/intermediate data (git-ignored)
models/                      # optional local weights (git-ignored)

.env.example                 # sample secrets; copy to .env locally
requirements.txt             # python deps
README.md                    # this file
LICENSE                      # choose MIT/Apache-2.0/etc.
```
> GitHub UI cannot create empty folders. Ensure `knowledge-base/README.md` (or `.gitkeep`) exists before pushing.

## Setup
**Python 3.10+** recommended.
```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -U pip
pip install -r requirements.txt
```
If you don’t have `requirements.txt` yet, a minimal set is:
```bash
pip install openai anthropic google-generativeai \
            sentence-transformers faiss-cpu llama-index \
            datasets evaluate rouge_score gradio tiktoken python-dotenv
```

### Configure API keys (.env)
Create a local `.env` (never commit) using `.env.example` as a template:
```
OPENAI_API_KEY=replace_me
ANTHROPIC_API_KEY=replace_me
GOOGLE_API_KEY=replace_me

# Optional defaults
OPENAI_MODEL=gpt-4o-mini
ANTHROPIC_MODEL=claude-3-5-sonnet-latest
GOOGLE_MODEL=gemini-1.5-flash
SENTENCE_TRANSFORMERS_MODEL=all-MiniLM-L6-v2
KBASE_DIR=knowledge-base
INDEX_PATH=indexes/default
```

## Quickstart
1. **Add documents**: Put a few tiny, non‑sensitive docs in `knowledge-base/samples/` (PDF/TXT/MD).
2. **Build index**: Run `notebooks/2_index_build.ipynb` **or** the CLI:
   ```bash
   python scripts/build_index.py --kb "$KBASE_DIR" --out "$INDEX_PATH" 
   ```
3. **Ask a question**: Run `notebooks/3_query_basics.ipynb` **or**:
   ```bash
   python scripts/query.py --index "$INDEX_PATH" --q "What is our refund policy?"
   ```
4. **Try the demo UI**:
   ```bash
   python scripts/serve.py  # launches a local Gradio app (e.g., http://127.0.0.1:7860)
   ```

### Sample prompts
- “Summarize the onboarding handbook into 5 bullets for a new engineer.”
- “From the travel policy, what’s the cap for hotel reimbursement in Mumbai?”
- “Draft an email to the vendor explaining the new payment terms; cite the contract clause.”

## Knowledge base guidelines
- Accepted types: **.pdf, .txt, .md, .docx, .csv, .json** (others can be added in loaders)
- Keep repo small: commit only **tiny samples**. Put real or large docs locally; they’ll be indexed into `indexes/`.
- If you need to version larger PDFs, prefer **Git LFS** or a `sources_manifest.jsonl` + fetch script.

## Evaluation (lightweight)
- Create `eval_pairs.jsonl` with 5–15 Q/A examples drawn from your docs:
  ```json
  {"q": "2+2?", "a": "4"}
  {"q": "Opposite of hot?", "a": "cold"}
  ```
- Measure simple accuracy (substring or exact match) to catch regressions.
- (Optional) Add `ragas` or llama‑index evals: Retrieval **Recall@k**, answer **Faithfulness/Groundedness**.

## Troubleshooting
- **Import errors** → re‑run `pip install -r requirements.txt` inside the active venv.
- **FAISS on macOS** → use `faiss-cpu`, not GPU.
- **No text from PDFs** → install `pypdf`/`unstructured` or fallback to OCR (slower, noisy).
- **Empty retrieval** → check chunk size/overlap, confirm `INDEX_PATH` matches, and that docs actually loaded.
- **Rate limits** → try smaller models, add retries, or reduce `k` and context size.

## Safety & privacy
- Don’t commit secrets or raw internal documents.
- Answers should cite the source doc + section when possible. If retrieval is empty, prefer a safe fallback.


