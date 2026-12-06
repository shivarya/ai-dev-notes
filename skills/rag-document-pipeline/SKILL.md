---
name: rag-document-pipeline
description: Parses PDFs into AI-ready Markdown and JSON with OpenDataLoader PDF (CPU, OCR hybrid mode, page and bounding-box citations), weighs table-of-contents retrieval (IBM STAIR research) against chunk-and-embed vector RAG, and points to runnable RAG starter templates in awesome-llm-apps. Use when the user asks to "convert PDFs to markdown for RAG", extract tables or scanned pages from PDFs, says RAG answers miss context or split procedures on long manuals or textbooks, or wants a working RAG or agent starter app. For choosing or running the local LLM itself, see run-local-llm.
---

# RAG Document Pipeline

Build reliable document retrieval pipelines by matching the ingestion parser and retrieval strategy to your documents—using OpenDataLoader PDF for fast CPU extraction with OCR and page citations, Table-of-Contents (TOC) retrieval when chunking breaks long structured books, and runnable templates to assemble the full stack.

## When to use / when not to

**Use when:**
- Extracting clean Markdown, HTML, or structured JSON (with page numbers and bounding boxes) from PDFs for RAG.
- Handling scanned PDFs, complex/borderless tables, or mathematical formulas on CPU without a GPU.
- Deciding whether a corpus of structured manuals or textbooks needs TOC-based retrieval instead of fixed-size vector chunks.
- Looking for working Python RAG, hybrid-search, voice, or MCP agent starter templates.

**Do not use when:**
- Searching source code inside a repository with a coding agent (agentic grep/read tools usually outperform vector RAG on code).
- Only selecting or running local LLM weights without document ingestion (see `run-local-llm`).

## Decision rules: Vector chunking vs. TOC retrieval

| Corpus shape | Retrieval approach | Why |
|---|---|---|
| Mixed PDFs, scans, reports, tables, or docs lacking a clean TOC | **Parse -> Chunk -> Vector / Hybrid Search** | OpenDataLoader PDF converts pages into Markdown/JSON with bounding boxes for citations, ready for standard vector stores (e.g., Qdrant). |
| Long, cleanly structured textbooks, policies, or technical manuals | **Structure-aware TOC retrieval** (IBM STAIR pattern or tree-index variants) | Fixed chunk boundaries split procedures and lose chapter hierarchy; routing over the TOC selects the exact leaf section as full context. |

## Steps

Before installing, check the official repo or docs and get the user's OK.

### 1. Parse PDFs into Markdown and JSON with OpenDataLoader PDF

**Prerequisites:** Java 11+ on `PATH` and Python 3.11+ (PyPI `requires_python >=3.11`, v2.5.24 as of 2026-12-06); no GPU required.

Install the package (add `[hybrid]` for OCR, complex tables, and formulas, plus the LangChain loader if needed):

```bash
pip install -U opendataloader-pdf
pip install -U "opendataloader-pdf[hybrid]"
pip install -U langchain-opendataloader-pdf
# Node.js alternative: npm install @opendataloader/pdf
```

**Local mode (fast native PDFs):** Pass all inputs in a single call because each invocation starts a JVM:

```python
import opendataloader_pdf

opendataloader_pdf.convert(
    input_path=["manual.pdf", "docs_folder/"],
    output_dir="output/",
    format="markdown,json",
)
```

Or via CLI:

```bash
opendataloader-pdf file1.pdf folder/
```

**Hybrid mode (scanned OCR in 80+ languages via EasyOCR default, complex tables, formulas):**

```bash
# Terminal 1: start the local hybrid AI backend
opendataloader-pdf-hybrid --port 5002

# Terminal 2: convert using hybrid mode
opendataloader-pdf --hybrid docling-fast file1.pdf
```

**LangChain integration:**

```python
from langchain_opendataloader_pdf import OpenDataLoaderPDFLoader

loader = OpenDataLoaderPDFLoader(file_path="document.pdf", format="text")
documents = loader.load()  # LangChain Documents; format can also be "markdown", "json" or "html"
```

Use the JSON output when building production RAG citations—it preserves element types, heading levels, page numbers, and bounding boxes.

### 2. Apply structure-aware TOC retrieval (IBM STAIR pattern)

When chunking causes missed context on well-organized manuals or textbooks:

1. **Extract a clean hierarchical Table of Contents** (chapter/section tree mapped to section text).
2. **Route queries to a leaf section instead of embedding chunks:** in IBM's STAIR, an LLM fine-tuned as a generative retriever (building on Differentiable Search Index, DSI) uses the TOC to return the section that answers the query, with under 0.05% hallucinated sections reported. Without a fine-tuned model, an approximation is to give an LLM the TOC and ask it to pick the section (the idea behind tools such as PageIndex); this is not STAIR itself and is untested here.
3. **Pass the retrieved leaf section's full text** to the answering LLM.

**Availability check:** the arXiv page (`arXiv:2609.03874`) links no code or model weights as of 2026-12-06, so you would fine-tune your own retriever. A Hugging Face dataset, [meghanadh/SearchTome](https://huggingface.co/datasets/meghanadh/SearchTome) (CC BY-SA 4.0, six domains), says it accompanies STAIR; it is not linked from arXiv, so treat its provenance as unverified.

### 3. Bootstrap the pipeline from `awesome-llm-apps`

Clone `Shubhamsaboo/awesome-llm-apps` (Apache-2.0) for runnable end-to-end examples rather than wiring boilerplate from scratch:

```bash
git clone https://github.com/Shubhamsaboo/awesome-llm-apps.git
cd awesome-llm-apps
```

Pick the directory matching your use case:
- `rag_tutorials/`: e.g. `qwen_local_rag/`, `deepseek_local_rag_agent/`, `llama3.1_local_rag/`, `local_hybrid_search_rag/`, `hybrid_search_rag/`, `vision_rag/`, `agentic_rag_with_reasoning/`, `corrective_rag/`.
- `starter_ai_agents/`: lightweight single-agent templates.
- `voice_ai_agents/` and `mcp_ai_agents/` for voice and MCP agents.
(Folder names as of 2026-12-06.)

Inspect each example's own README and dependency list before installing requirements or entering API keys.

## Options compared

| Tool / approach | What it is for | When to pick it | Official repo / docs |
|---|---|---|---|
| **OpenDataLoader PDF (local)** | Fast CPU PDF-to-Markdown/JSON/HTML converter | Native digital PDFs where speed and citation metadata matter | [opendataloader-project/opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf) |
| **OpenDataLoader PDF (hybrid)** | Local backend adding EasyOCR (80+ langs), formulas, complex tables | Scanned documents or dense, borderless tables | [opendataloader-project/opendataloader-pdf](https://github.com/opendataloader-project/opendataloader-pdf) |
| **IBM STAIR (research pattern)** | Fine-tuned TOC generative retriever (no chunking or vector DB) | Research or custom fine-tuning on strictly structured books/manuals | [arXiv:2609.03874](https://arxiv.org/abs/2609.03874) |
| **awesome-llm-apps** | 100+ open-source RAG, voice, MCP, and agent example apps | Starting a prototype with working vector/agent glue code | [Shubhamsaboo/awesome-llm-apps](https://github.com/Shubhamsaboo/awesome-llm-apps) |

## Caveats

- **OpenDataLoader PDF benchmarks (as of Nov 2026):** The 0.907 benchmark score and throughput numbers (~60+ pages/s local and ~2+ pages/s hybrid on Apple M4; "100+ pages/s" claimed in video) are self-reported by the project—benchmark on your own PDFs. License is Apache-2.0 for v2.0+ (MPL-2.0 for earlier versions).
- **IBM STAIR claims (as of Nov 2026):** Recall@1 of 82.6% on SearchTome (18 books across 6 domains, vs. DSI 76.9%, DPR 68.7%, BM25 59.5%) and <0.05% hallucinated section routing are author-reported on their own benchmark. Requires a clean TOC and a fine-tuned retriever; no official code is linked from arXiv (`2609.03874`).
- **Template dependencies:** `awesome-llm-apps` examples mix providers (OpenAI, Gemini, DeepSeek, Llama, Cohere, Qdrant) and third-party packages; verify licenses and API costs per folder before shipping commercially.

## Credits

- OpenDataLoader PDF parser: video by @sarang.tech (https://www.instagram.com/reel/DXJ4AAqgW4F/); repo: https://github.com/opendataloader-project/opendataloader-pdf
- IBM STAIR TOC retrieval: video by @parthknowsai (https://www.instagram.com/reel/DdbbzP3xuer/); paper: https://arxiv.org/abs/2609.03874
- Awesome LLM Apps templates: video by @blurred_ai (https://www.instagram.com/reel/DRYxd25jgWT/); repo: https://github.com/Shubhamsaboo/awesome-llm-apps
