<h1 align="center">Foundry AI</h1>

<p align="center">
  <b>Custom RAG systems and AI agents that answer accurately from your own data.</b>
</p>

<p align="center">
  LangGraph · FAISS · Pinecone · Claude &amp; OpenAI · Python · FastAPI
</p>

---

Most "AI chatbots" hallucinate because retrieval is an afterthought. I build the part that
actually decides whether an answer is right — the retrieval layer — and I measure it before I
ship it.

### What I build

- **Custom RAG chatbots** — trained on your documents, with document-aware chunking, a vector
  store engineered for your data, and answers that cite their sources.
- **LangGraph agents** — multi-step agent workflows with tool use, memory, and guardrails, built
  as production Python you own.
- **Vector store & ingestion pipelines** — Pinecone, FAISS, or pgvector; chunking, embeddings,
  and retrieval tuned to your document types, with a reranking stage for precision.

### How I work

- **Retrieval quality first.** Chunking and vector-store choices are matched to your corpus, not
  copy-pasted from a template.
- **Measured, not vibes.** Every build ships with a retrieval-accuracy evaluation on your own
  questions — you see the numbers before handoff.
- **You own the code.** Production Python and setup docs. No locked platform, no vendor lock-in.

### Featured work

📦 **[rag-docs-chatbot](https://github.com/foundry-ai-dev/rag-docs-chatbot)** — a complete,
runnable reference RAG pipeline: document-aware chunking, a custom FAISS vector store, a LangGraph
agent (query rewrite → retrieve → rerank → cited answer), and an evaluation harness that reports
**measured retrieval hit-rate**. MIT-licensed, CI-tested.

### Work with me

I take on custom RAG and AI-agent projects on Fiverr:
**[fiverr.com/foundry_ai](https://www.fiverr.com/foundry_ai)**

<sub>Based in the United States.</sub>
