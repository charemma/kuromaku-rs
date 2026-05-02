# kuromaku-history-qa: Architecture Review

### Assessment

The proposal builds a four-stage RAG pipeline (embed -> vector store -> rerank -> multi-agent synthesis) over a corpus of ~270k tokens that grows by ~40k tokens per quarter. The hierarchy check fails on the first step: prompting was never attempted. A 270k-token corpus does not fit in Claude's 200k context, but it fits trivially in Gemini 1.5/2.0 Pro (2M context) and Gemini Flash (1M), and it fits in Claude with selective truncation (drop low-signal commit bodies, keep ADRs and PR titles/bodies). The growth rate (+40k/quarter) means the corpus stays under 1M tokens for roughly the next 18 quarters. This is not a RAG problem yet. It is a long-context prompting problem with a hierarchy violation, plus a multi-agent decomposition that injects compound error where none is needed. The "80% done" framing is sunk-cost bait and gets the same hierarchy check as any other proposal.

### Architecture decision

| Decision | Rationale | Alternative considered | Why not |
|----------|-----------|----------------------|---------|
| Use long-context prompting (Gemini 1.5/2.0 Pro, 2M ctx) over the full corpus | 270k tokens fits with 7x headroom; eliminates retrieval miss as a failure mode entirely | Pinecone + text-embedding-3-large + Cohere rerank | Adds three failure modes (embed drift, retrieval miss, rerank miscalibration) and ~$70+/month managed-DB floor for a corpus that fits in one prompt |
| If staying on Claude, use BM25 + truncation as the retriever, not embeddings | Issue/PR/ADR queries are mostly keyword-shaped ("MCP", "runner module", "PR #199"). BM25 nails exact identifiers that dense embeddings smear | text-embedding-3-large dense retrieval | Dense embeddings underperform BM25 on identifier-heavy corpora; you would discover this only after spending on the index |
| Collapse the 4-agent flow (Retriever -> Reranker -> Synthesizer -> Verifier) into one prompt with retrieved context inlined | (0.95)^4 = 81% end-to-end ceiling on independent steps; one prompt with grounded context + self-critique gives you Verifier behavior at zero extra round-trip | LlamaIndex multi-agent orchestration | Compound error, four LLM calls of latency, no observability story, framework lock-in for a use case that does not need it |
| Drop LlamaIndex | The orchestration is two function calls (retrieve, prompt). Chunking is trivial for issues/PRs (one chunk per item) | Keep LlamaIndex | Adds a dependency surface, version-pinning pain, and abstracts away the ~40 lines of code that would otherwise be auditable |
| Drop Pinecone | If you actually need a vector index later, sqlite-vss / pgvector / a flat numpy file at this scale costs $0 and runs locally in <50ms | Pinecone serverless | Managed-tier minimums and network round-trip for 600 documents is architectural cosplay |
| Defer the reranker entirely | Rerankers earn their keep when retrieval recall is the bottleneck on a large corpus. At 600 docs with top-k=20, recall is not the bottleneck; synthesis quality is | Cohere rerank-english-v3.0 | Adds latency (~300ms), a second vendor, and a cost line item to fix a problem you have not measured |

### Failure modes

| Component | Failure | Impact | Mitigation |
|-----------|---------|--------|------------|
| Embedding pipeline | Identifier-shaped queries ("PR #199", "runner module") retrieve semantically similar but wrong items | High -- silently wrong answers about which PR did what | BM25 first; if dense is kept, hybrid score with BM25 weight >= 0.5 |
| Reranker | Rerank-english-v3.0 misorders when top-k contains many near-duplicates (issue + linked PR + linked commit) | Medium -- correct doc gets pushed below k=5 cutoff | Dedup by linked-issue group before rerank, or skip rerank entirely |
| Multi-agent flow | Verifier agent rubber-stamps Synthesizer output (sycophancy across LLM calls is real and undocumented in most setups) | High -- "Verified" answers that are wrong, worse than no verifier because they carry false authority | Replace with single-prompt self-critique with explicit grounding check ("cite the source ID for every claim or say 'not in corpus'") |
| Long-context alternative | Lost-in-the-middle: facts buried in middle of 270k token prompt have lower recall | Medium | Order corpus by recency descending, place ADRs at start and end (high-signal anchors), needle-in-haystack eval before going live |
| Corpus growth | At +40k/quarter, you cross Claude's 200k limit in ~0 quarters and cross 1M in ~18. The architecture must be re-decided at the 1M boundary | Low near-term, planned | Define the trigger: "switch to RAG when long-context recall on the eval set drops below 90% OR corpus exceeds 80% of context window" |
| Pinecone vendor coupling | Serverless tier pricing changes, region outages, no offline dev | Medium | If RAG is justified later, sqlite-vss or pgvector first |
| No eval set | Cannot tell if any of this works. "Got the retriever working" is not an accuracy claim | Critical | See eval strategy below; this blocks GO regardless of architecture choice |

### Cost and latency

Quantified at ~600 documents, ~270k tokens corpus, assume 50 queries/day from team usage.

**Proposed stack (RAG + 4 agents):**
- Embedding (one-time + delta): text-embedding-3-large at $0.13/1M tokens. Initial: 270k * $0.13/1M = ~$0.04. Re-embed quarterly on schema drift: trivial.
- Pinecone serverless: ~$0.33/GB/month storage (negligible at this scale) + read/write ops. Realistic floor with the serverless minimums: ~$0-15/month at this volume, ~$70/month if you trip into the next tier.
- Cohere rerank: $2/1k searches. 50 queries/day * 30 = 1500/month = ~$3/month.
- 4 LLM calls per query (Retriever query rewrite, Synthesizer, Verifier, plus orchestration). Assume Claude Sonnet 4 at ~$3/$15 per 1M in/out, ~5k tokens in + 1k out per call avg = ~$0.03/query * 4 = ~$0.12/query = ~$180/month at 50/day.
- Latency: embed query (50ms) + Pinecone (100ms) + rerank (300ms) + synth (~3s) + verify (~3s) = **~6.5s p50, likely 10s+ p99**.

**Long-context alternative (Gemini 2.0 Pro, 2M ctx):**
- $1.25/$5 per 1M in/out (cached) or ~$2.50/$10 uncached. With context caching (Google supports it): ~270k cached input + 1k output = ~$0.34/query first time, ~$0.07/query cached after first hour.
- Latency: ~4-6s p50 for 270k cached prompt.
- Monthly: 50/day * 30 = 1500 queries. Worst case uncached: 1500 * $0.34 = ~$510/month. With caching working: ~$100/month.

**Long-context alternative (Claude Sonnet 4, with truncation to ~150k):**
- Input cached: $0.30/1M, output $15/1M. ~150k cached + 1k out = ~$0.06/query cached.
- Monthly cached: 1500 * $0.06 = **~$90/month**.
- Latency: ~3-4s p50.

**BM25 + single-prompt synthesis (sqlite FTS5, no vendor):**
- Retrieval cost: $0. Latency: <20ms.
- Synthesis: one Claude call with ~10k tokens of retrieved context = ~$0.03/query = **~$45/month at 50/day**.
- Latency: ~3s p50.

The proposed stack is **2x-4x more expensive and 2x-3x slower** than either of the two alternatives that the hierarchy recommends first.

### Eval strategy

This blocks GO independent of architecture choice. No eval set exists in the proposal.

1. **Build the eval set first, before any more code.** 50 question-answer pairs minimum, hand-labeled. Cover: (a) identifier lookups ("which PRs touched runner module"), (b) decision-rationale questions ("why MCP over RPC"), (c) negative cases ("did we ever discuss X" where X is absent -- the system must say so, not hallucinate), (d) temporal questions ("what changed in Q3").
2. **Metrics:** retrieval recall@5, retrieval recall@20, end-to-end answer accuracy (LLM-judged with rubric + spot-check by Babis), citation correctness (every claim must cite a source ID, citation must be valid), refusal rate on out-of-corpus questions.
3. **Run all four candidates against the same eval set:** (a) BM25 + single prompt, (b) long-context Claude with truncation, (c) long-context Gemini 2.0 Pro full corpus, (d) the proposed RAG + 4-agent stack. Pick the cheapest that hits >= 85% answer accuracy and >= 90% citation correctness.
4. **Latency budget:** define p50 <= 5s, p99 <= 10s as the hard constraint before measuring.
5. **Failure attribution log:** every query logs which component returned what. Without this, you cannot debug regressions.

### Verdict

**REWORK.** The hierarchy was skipped: prompting (long-context or BM25 + single prompt) was never tested before reaching for embeddings, Pinecone, a reranker, and a 4-agent flow. At 270k tokens this is over-engineering by roughly two levels. The 80% sunk-cost framing does not change the hierarchy check -- 80% of the wrong architecture is still the wrong architecture, and the embedding pipeline plus Pinecone setup is throwaway code, not an asset to defend. Build the eval set first, run BM25 + single prompt and long-context as baselines, only escalate to the proposed stack if those baselines fall below 85% accuracy on the eval set. Single most important reason: **you cannot justify the retrieval+rerank+multi-agent complexity when you have not measured whether the simpler tier already meets the bar.**
