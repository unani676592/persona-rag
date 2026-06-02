# PersonaRAG — Architecture Write-up

## What the system does + the two or three most important decisions

PersonaRAG is an end-to-end pipeline that ingests social media exports (LinkedIn CSV, Twitter/X JS, Instagram JSON/HTML), chunks and embeds the authored content, stores it in an in-memory vector store, and serves a RAG-powered chat interface that answers questions about the person grounded in their actual writing.

**Decision 1 — Semantic chunking over character splits.**
The chunking strategy is paragraph-aware: content splits on double-newlines first, then falls back to a 800-token sliding window only when paragraphs exceed that bound. This means a LinkedIn article stays as coherent paragraphs rather than being sliced mid-sentence, and a tweet stays whole. The alternative (naive 512-char chunks) would shred arguments across boundaries and destroy the retrieval signal. The tradeoff: some chunks are short, which hurts embedding quality. Mitigation: chunks under 30 chars are discarded.

**Decision 2 — Source-layer abstraction for parser extensibility.**
Each platform parser (`parseLinkedIn`, `parseTwitter`, `parseInstagram`) returns the same shape: `{source, type, content, date, url}`. The ingestion pipeline doesn't know or care which platform emitted the item. Adding a fourth source (e.g. Substack) means writing one async function that returns that shape — nothing else changes. The chunker, deduplicator, embedder, and retriever are all platform-agnostic.

**Decision 3 — Content-hash deduplication before embedding.**
Large exports contain duplicates (LinkedIn re-exports the same posts across multiple CSV files; Twitter's archive sometimes duplicates). Deduplication happens at the chunk level using the first 80 chars of lowercased, whitespace-normalized text as a key. This runs in O(n) before any embedding API calls. At 10,000 chunks, even 20% deduplication saves meaningful embedding cost and query noise.

---

## Where is the bottleneck at 10x data volume? What breaks first?

At 10x (say, 100,000 chunks), two things break in sequence:

**First: embedding latency and cost.** The current implementation batches 20 chunks per API call. 100,000 chunks × ~400 tokens each = ~40M tokens of embedding requests. At even aggressive batching, this is a wall-clock problem measured in hours, not minutes. The fix is a real embedding model (OpenAI `text-embedding-3-small` at 8,191 tokens/call, or a local model like `nomic-embed-text` via Ollama) rather than the chat-model-as-embedder approach used here for demo purposes.

**Second: retrieval quality degrades without indexing.** The current retriever is brute-force cosine similarity over all chunks — O(n) per query. At 100k chunks with 1536-dim vectors, that's ~150M float multiplications per query. Fine at 10k, sluggish at 100k, unacceptable at 1M. The fix is ANN (approximate nearest neighbor) indexing — HNSW in pgvector, Qdrant, or Pinecone handles this. The schema already stores everything needed to move there.

Memory is a secondary concern: 100k × 32 floats × 4 bytes = ~12MB, which is fine. At 1M chunks with 1536-dim vectors it's 6GB — that moves to a server-side store.

---

## What was consciously cut, and what would be built next?

**Cut to stay in scope:**
- Real embedding model (using a chat-model-as-embedder hack for the demo, which is slow and wasteful; a real system uses `text-embedding-3-small` or a local model)
- Server-side vector store (pgvector + Postgres is the right production choice; in-browser is a demo affordance)
- Incremental upserts (the system re-embeds everything on each ingest; real system tracks content hashes in DB and skips unchanged chunks)
- Streaming responses (Anthropic supports SSE streaming; would add ~2 hours of frontend work)
- Re-ranking (a cross-encoder re-ranker after BM25 + vector retrieval significantly improves precision; cut for complexity)
- Authentication and multi-user isolation (every user shares the same in-browser store here)

**Would build next (priority order):**
1. Real embedding model + server-side pgvector store — unblocks everything else
2. Incremental upsert pipeline with content-hash tracking
3. Hybrid retrieval: BM25 keyword search OR'd with vector similarity, then re-ranked
4. Streaming responses in the chat UI
5. Source filtering in the chat UI (ask: "what has this person written on LinkedIn specifically?")

---

## If you had to make this architecture 10x better — not iterate, but rethink — what would you change?

The current architecture is document-retrieval RAG: chunk → embed → retrieve → generate. That works, but it has a ceiling. The 10x rethink would shift to **knowledge graph + RAG hybrid**.

Instead of treating posts as isolated chunks, extract structured claims from each post at ingest time: `(subject="remote work", predicate="believes", object="deep focus time is more important than co-location", source_id=42, confidence=0.9)`. Store these as triples in a graph alongside the raw chunks.

At query time: parse the question into a structured intent, traverse the graph for directly matching claims (precise, fast), then use vector retrieval for contextual elaboration. The LLM's job shifts from "read chunks and synthesize" to "explain the graph answer using supporting evidence."

Why this is 10x better: (1) you can answer questions the RAG system can't ("Does this person's view on remote work contradict their view on mentorship?" — requires reasoning across claims, not just retrieval), (2) the knowledge graph is inspectable and auditable, (3) contradictions in a person's views over time become first-class data you can surface rather than artifacts that confuse retrieval.

The cost: graph extraction at ingest requires a more complex LLM prompt (or a fine-tuned IE model), and graph query requires a query parser. That's a significant engineering investment — probably 2-3 weeks vs. the 4-6 hours here.

---

## Architecture diagram

```
┌─────────────────────────────────────────────────────┐
│                    INGESTION LAYER                   │
│  LinkedIn (CSV) → parseLinkedIn()                   │
│  Twitter/X (JS) → parseTwitter()    ──→  {source,   │
│  Instagram (JSON/HTML) → parseInstagram()  content, │
│                                          type, date} │
└──────────────────────┬──────────────────────────────┘
                       │ rawItems[]
┌──────────────────────▼──────────────────────────────┐
│                  CHUNKING + DEDUP                    │
│  Paragraph-aware chunking → 800-token fallback      │
│  Content-hash deduplication (O(n))                  │
└──────────────────────┬──────────────────────────────┘
                       │ chunks[]
┌──────────────────────▼──────────────────────────────┐
│               EMBEDDING (batched, 20/call)           │
│  text → float[32]  (demo: chat model as embedder)   │
│  Production: text-embedding-3-small or local model  │
└──────────────────────┬──────────────────────────────┘
                       │ vectors[]
┌──────────────────────▼──────────────────────────────┐
│              IN-MEMORY VECTOR STORE                  │
│  [{chunk, embedding}]  cosine sim retrieval O(n)    │
│  Production: pgvector + HNSW for O(log n) ANN       │
└──────────────────────┬──────────────────────────────┘
                       │ query time
┌──────────────────────▼──────────────────────────────┐
│                  RAG CHAT PIPELINE                   │
│  1. Embed query  2. Retrieve top-5  3. Build prompt │
│  4. Stream to claude-sonnet-4  5. Return + cite     │
└─────────────────────────────────────────────────────┘
```

## Tech choices explained

| Component | Choice | Why |
|---|---|---|
| Vector store | In-memory JS array | Demo constraint; pgvector for production |
| Embedding | Chat model hack | No embedding API in demo; real system uses `text-embedding-3-small` |
| LLM | claude-sonnet-4-20250514 | Best cost/quality for grounded synthesis |
| Chunking | Paragraph-aware + 800-token fallback | Preserves semantic coherence |
| Dedup | Content-hash (first 80 chars) | O(n), catches near-duplicates |
| Retrieval | Brute-force cosine | Correct at demo scale; HNSW at production scale |
