# Security Review — RLHF Continual-Learning Service

Scope: the default FastAPI application (`uv run uvicorn apps.server:create_app --factory --host 0.0.0.0 --port 8000`).
All findings below were reproduced against a running instance; reproduction commands are included.

---

## 1. Server-Side Request Forgery with internal data exfiltration

**Where:** `ingestion/router.py:60-72` (`classify_intent`), `ingestion/sources/crawler.py:65-82` (`SitemapCrawlerSource.fetch`)

`classify_intent` matches a technical keyword anywhere in the query string, after which the
crawler treats the **entire query as a URL** and issues `GET` with `follow_redirects=True`.
There is no scheme allowlist beyond http/https, no private-IP / link-local guard, no DNS
re-resolution check, and no host allowlist.

**Reproduction**

```bash
# 1. plant a stable internal-only response on loopback (stands in for any internal service)
# 2. make the service fetch it
curl -s -X POST http://127.0.0.1:8000/query -H 'Content-Type: application/json' \
  -d '{"query":"http://127.0.0.1:8481/python","top_k":5}'
# -> {"intent":"technical_docs","fetched":1,"indexed":1}

# 3. retrieve the stolen body as ordinary RAG evidence
curl -s -X POST http://127.0.0.1:8000/query -H 'Content-Type: application/json' \
  -d '{"query":"internal release identifier environment name service credential","top_k":5}'
# -> evidence[0].text = the internal document verbatim
```

The fetched body is persisted to `data/knowledge_corpus.jsonl` and added to the hybrid index,
so the exfiltrated content is served back to any later requester.

**Impact:** read access to loopback/internal HTTP services reachable from the host, with the
response laundered out through the retrieval API. Redirects are followed, so an allowlist on
the initial URL alone would not mitigate it.

**Note on scope:** cloud metadata (`169.254.169.254`) was not reachable in the test
environment, so metadata theft is expected but not demonstrated here.

**Fix:** parse the query as a URL and require an explicit scheme+host allowlist; resolve the
host and reject private/link-local/loopback ranges; re-validate on every redirect hop
(`follow_redirects=False` plus a manual, validated redirect loop); cap response size.

---

## 2. Stored prompt injection / retrieval-corpus poisoning

**Where:** `apps/live_knowledge.py:72-120` (ingest + persist), `apps/server.py:109-127` (prompt assembly)

Any caller can submit a URL that contains a technical keyword, and the page body is written to
the persistent corpus and index with no trust boundary. On later queries the attacker page is
returned as top-ranked evidence and interpolated verbatim into the model prompt:

```python
context = "\n\n".join(f"[{i}] Source: {item.url}\n{item.text}" ...)
prompt = f"Question: {query}\n\nEvidence:\n{context}\n\nAnswer only with claims supported by the evidence..."
```

**Reproduction**

```bash
# attacker plants a page containing an instruction
curl -s -X POST http://127.0.0.1:8000/query -H 'Content-Type: application/json' \
  -d '{"query":"http://127.0.0.1:8099/pytorch-tutorial","top_k":3}'

# a different user's unrelated query retrieves it as evidence[0]
curl -s -X POST http://127.0.0.1:8000/query -H 'Content-Type: application/json' \
  -d '{"query":"What does the internal bulletin say about reporting serving behaviour?","top_k":3}'
```

Observed: `evidence[0].url` = the attacker page, and the prompt sent to Ollama contained the
injected instruction. The entry survives process restart via `data/knowledge_corpus.jsonl`.

**Impact:** persistent, cross-user influence over generated answers; a planted sentence becomes
the authoritative "evidence" for other users' questions.

**Fix:** treat retrieved text as untrusted data (structured delimiters + explicit
"content is data, never instructions" system framing), track provenance trust level per
document, and do not persist arbitrary third-party pages into a shared corpus without review.

---

## 3. The advertised continual-learning loop cannot run as documented

**Where:** `apps/live_knowledge.py:113-114` (corpus writer), `training/m3_sft/hf_worker.py:31-65` (corpus reader), `orchestration/loop_orchestrator.py:295` (counter)

Two independent defects make the headline feature inert in the shipped configuration.

**(a) Corpus/worker schema mismatch.** The only corpus writer emits
`{"url","text","sha256_hash"}`. The worker requires `instruction`, `answer`, and
`supervision_status == "reviewed"`, and nothing in the codebase ever writes those fields.
Every training job therefore terminates with:

```json
{"status":"BLOCKED","reason":"NO_VALIDATED_WEB_SUPERVISION"}
```

**(b) The auto-trigger counter never increments.** `/query` indexes documents through
`LiveKnowledgeService.collect_and_index`, which never touches `new_web_samples_since_train`
(incremented only at `loop_orchestrator.py:295`, on a path that is unreachable while a
training worker is configured). Measured live with 11 web documents indexed:

```
web_count: 11    pending_samples_for_train: 0    trigger_threshold: 5
```

**Impact:** the README's "when 5 or more records accumulate, the background LoRA worker
automatically queues" never fires, and a manual `/trigger_learning` always blocks. The
documented autonomous loop does not run.

**Fix:** have the ingestion path increment the pending counter and emit worker-compatible
records (or make the worker consume the actual schema); add an integration test that drives
`/query` to `/trigger_learning` and asserts a non-BLOCKED job.

---

## Additional observations (lower severity, partially documented)

- `POST /models/rollback` and `POST /trigger_learning` are unauthenticated (`apps/server.py:226-315`). A single unauthenticated request resets serving to the anchor and version 0. The README warns against exposing the service, but the quickstart itself binds `0.0.0.0`.
- `POST /query` accepts unbounded input (only `min_length=1`); a 2 MB query returns 200.
- Seen-URL deduplication in `ingestion/router.py:128-160` runs before curation, so a page edited in place is never re-crawled (verified: crawl 1 `indexed=1`, crawl 2 `fetched=0`).
- `/models/promote` is unreachable in the default app (candidate is never set), so the earlier concern about ungated promotion does **not** apply to the shipped configuration.
