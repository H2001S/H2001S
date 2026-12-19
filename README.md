## Hi there 👋

# Hichem Sboui

**AI Engineer — applied AI & LLM systems.** I build retrieval and document-intelligence
systems that run in production: ingestion, retrieval architecture, evaluation, and the
backend around them.

Based in Tunis 🇹🇳 · open to international relocation and remote roles.

---

### What I work on

**Retrieval that survives real documents.** Most RAG demos work because the corpus is
clean. The interesting problems start at malformed tables, flat heading hierarchies,
and the same term meaning two things in two manuals. That's most of what I do.

**Grounding over fluency.** An answer that reads well and cites nothing is a liability.
I build verification into the pipeline rather than onto the end of it.

**Evaluation as a regression surface.** Retrieval quality degrades silently. I test it
like code.

---

### Selected work

**[SBFLOW_pipeline](https://github.com/H2001S/SBFLOW_pipeline)** — multi-tenant document-
intelligence backend. 9-stage ingestion (MinerU extraction, vision table correction,
heading-hierarchy recovery, contextual chunk prefixes) and a 10-step query pipeline
(reformulation → routing → hybrid search → rerank → neighbor expansion → generation →
grounding verification). 22 test suites. FastAPI · Qdrant · Supabase · Claude · Cohere.

Professionally I own an AI product line end to end: a production RAG copilot over
technical documentation, a market-intelligence platform built on Prefect, dbt and Azure,
and the data infrastructure behind a multi-jurisdiction monitoring product — Playwright
scrapers, a harmonized schema, and Elasticsearch indexing across ~14 countries.

Earlier work: a knowledge assistant over 100,000+ internal documents using OpenAI
embeddings, Qdrant and a custom LLM reranker, with LangGraph orchestrating multi-turn
tool selection; and a fine-tuned BERT classifier over 25,000+ vulnerability entries,
reaching 92% accuracy behind a REST API for real-time inference.

---

### Stack

`Python` `FastAPI` `AsyncIO` · `Qdrant` `Elasticsearch` `PostgreSQL` `Supabase`
`LangGraph` `Claude` `OpenAI` `Cohere` · `Prefect` `dbt` `Playwright`
`Docker` `GitHub Actions` `Azure` · `Next.js` `TypeScript`

---

📫 hichem2001.sboui@gmail.com · [LinkedIn](https://linkedin.com/in/hichem-sboui-3788081a7)
