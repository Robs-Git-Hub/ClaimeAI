# Upstream Notification — doc-rag-backend Phases 21 + 22 (search confidence, exercises)

**Date:** 2026-11-25 (written); **deployed 2026-11-26** (`main` 6197db4)
**From:** doc-rag-backend (Goal 2 deploy to `https://api.ragtogo.com`)
**Affects:** ClaimeAI corpus RAG route (`/search` client)

All changes are backward compatible: new response fields are optional, and existing calls behave as before.

## 1. Search confidence (Phase 21)

Search used to return its best hits even when none of them answered the query. For example, "cyber capacity building" on prod returned a UN-voting paper with a rerank score of 0.04. Responses now say when that happens.

| Field               | Where      | Meaning                                                                                                                                                                                                                                                                                  |
| ------------------- | ---------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `no_good_match`     | response   | `true` when no result reaches the rerank floor (0.50). Treat it as "the corpus has no evidence for this query", not as weak evidence                                                                                                                                                     |
| `confidence`        | each chunk | `high` (rerank ≥ 0.80), `medium` (≥ 0.50), `low` (< 0.50)                                                                                                                                                                                                                                |
| `confidence_signal` | response   | `rerank`, or `none` when rerank was off or failed. With `none`, the bands, `score_floor` and `no_good_match` are `null` (unknown). One exception: when nothing was retrieved at all (including an empty exercise or a scope with no overlap), `no_good_match` is `true` even with `none` |
| `score_floor`       | response   | The floor used (`null` with signal `none`). It is server config (`DOC_RAG_CONFIDENCE_FLOOR`), so read it from the response rather than hard-coding 0.50                                                                                                                                  |
| `min_score_applied` | response   | Whether a `min_score` filter was applied (`false` when rerank didn't run: it filters on the rerank score only)                                                                                                                                                                           |

- **Default is flag only:** nothing is removed; every chunk comes back with a `confidence` band. Pass `min_score=0.5` (GET or POST) to drop chunks below a rerank score. Real evidence was seen at rerank 0.25–0.38, so filtering is opt-in.
- `min_score` filters the `top_k` results already chosen (no backfill), and `no_good_match` is judged at the floor **before** `min_score`. So with a strict `min_score` (say 0.6) an empty list with `no_good_match: false` means "nothing at or above 0.6", not "no evidence".
- Use `confidence` or `scores.rerank` for evidence decisions, not `scores.dense`: with query transform on, dense compares the chunk with an LLM's hypothetical answer, and it is null for keyword-only hits.
- Calibration (16 queries, 160 rated passages, draft-baseline labels) is in doc-rag-backend `docs-meta/21-search-confidence-findings.md`; current settings are in `docs-meta/11-search-settings-register.md`.

## 2. Exercises (Phase 22)

An exercise is a named set of documents. A document can belong to several.

```bash
# List exercises with live stats (document and chunk counts, years, metadata coverage)
curl -H "X-API-Key: $KEY" https://api.ragtogo.com/exercises

# Search one exercise (IDs resolved server-side; unknown exercise → 404, empty → no results;
# with document_ids as well, the two are intersected)
curl -G -H "X-API-Key: $KEY" https://api.ragtogo.com/search \
  --data-urlencode "q=global south abstentions" --data-urlencode "exercise=EXERCISE_ID"

# Long document_id lists: POST /search with a JSON body (GET is capped at about 450 IDs by URL length)
curl -X POST -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
  https://api.ragtogo.com/search \
  -d '{"query": "…", "document_ids": ["d_…", "d_…"], "min_score": 0.5}'

# Ingest straight into an exercise
curl -X POST -H "X-API-Key: $KEY" -H "Content-Type: application/json" \
  https://api.ragtogo.com/documents -d '{"pdf_path": "…", "exercise": "EXERCISE_ID"}'
```

- Names are unique lower-case kebab slugs (`un-votes-on-ukraine`), so you can use them in your own config. The API takes the `ex_…` ID; look it up by name in `GET /exercises`.
- Prod now has **`un-votes-on-ukraine`** (ID `ex_Ad-T1XxTxOyt`, created 2026-11-26), holding the 4 prod papers (187 chunks): Nurullayev & Papa 2023, Kim et al. 2023, de Carvalho 2025, Zeng 2026.
- Ingest with `exercise`: if the document is ingested but linking fails, the response says `completed` and carries `exercise_link_error`; link it again with `POST /exercises/{id}/documents`.
- `POST /search` with `"document_ids": []` searches nothing. GET with a blank `document_ids` still means no filter.
- **Careful:** `DELETE /exercises/{id}` also deletes any document that no other exercise holds (database and vectors). To keep documents, unlink them first or don't delete the exercise.

## Action

- Optional: show "no evidence in the corpus" when `no_good_match` is true, instead of citing the weak hits.
- Optional: scope searches with `exercise=` once ClaimeAI has its own exercise.
