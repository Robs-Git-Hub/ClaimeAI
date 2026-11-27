# Upstream Notification — doc-rag-backend Phase 23 (multi-format ingest, full-text search fix)

**Date:** 2026-11-27; **deployed 2026-11-27** (`main` 770d3fc)
**From:** doc-rag-backend (Phase 23 deploy to `https://api.ragtogo.com`)
**Affects:** ClaimeAI ingest calls (`POST /documents`) and corpus RAG route (`/search`)

All changes are backward compatible: existing calls keep working.

## 1. Ingest takes more formats, with `file_path` (Phase 23.2)

`POST /documents` now accepts PDF, Word, HTML, Markdown and plain text.

```bash
curl -X POST -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
  https://api.ragtogo.com/documents -d '{"file_path": "/data/pdfs/notes.docx", "title": "…"}'
```

- **New field `file_path`.** `pdf_path` still works as a deprecated alias for any format; send one of the two, not both (422). Switch to `file_path` when you next touch the call.
- **Accepted suffixes** (any case): `.pdf .docx .html .htm .md .markdown .txt`.
- **New errors, returned before any document is created:**
  - `415` unsupported type (for example `.rtf`, `.pptx`); `detail` lists the accepted types.
  - `413` file over the size limit (default 200 MB, server config `DOC_RAG_INGEST_MAX_FILE_MB`).
  - A corrupt file is created and then fails at the `parsing` stage with a message naming the file and format.
- **Non-PDF documents have no page numbers or bounding boxes** (`page_number` is null on their chunks) and no GROBID references. Citations to them can't point at a page.

## 2. Full-text search arm fixed (Phase 23.1, finding F8)

The keyword arm of hybrid search used to require every word of the query in one chunk, so it almost never matched a natural-language question. Now any query word counts, and chunks that match more words rank higher.

- **What you'll see:** with the default (hybrid + rerank) results are about the same; the reranked top 10 found 19 of 19 test targets before and after. Hybrid without rerank, or `mode=fts`, now returns keyword hits where it returned nothing.
- **Cost:** the keyword query takes about 1.2 s instead of 0.3 s. It runs alongside the dense search, so total latency should rise less than that.
- Numbers: doc-rag-backend `docs-meta/23-fts-f8-findings.md`; settings in `docs-meta/11-search-settings-register.md` (K2).

## Action

- Optional: send `file_path` instead of `pdf_path` in new code.
- Optional: handle `413` and `415` from `POST /documents` with a clear message to the user.
