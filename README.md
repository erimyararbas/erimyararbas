## Hi, I'm Erim

AI & automation engineer in Istanbul. I build LLM agents, MCP servers, RAG and data pipelines that non-technical teams use every day, and I measure whether they actually work.

Mathematics Engineering, Yıldız Technical University (2026).

### What I work on

At a German manufacturing technology company (custom CNC, sheet metal, 3D-printed and molded parts):

- **Claude for the whole team:** MCP servers that let about 20 colleagues in sales, accounting and operations work with our business systems by chatting with Claude, with confirmation steps before any change.
- **AI agents in production:** a lead research agent built on the Claude Agent SDK that researches every new inquiry and writes a sales card, with evals, guardrails and per-lead cost limits.
- **Data for agents:** a BigQuery + dbt warehouse that links records from several tools into one history per job, so agents read clean data.

### Featured projects

**[RAG RFQ Search](https://github.com/erimyararbas/rag-rfq-search)**: retrieval-augmented search over multilingual (EN/DE/TR) RFQs with Postgres + pgvector, hybrid search, local reranking and Claude citations. Every design choice is measured on a labelled query set, including the results that went against the plan.
`Python` `pgvector` `PostgreSQL` `FastAPI` `Claude API` `Docker` `pytest`

**[RFQ MCP Server](https://github.com/erimyararbas/rfq-mcp-server)**: an MCP server that lets Claude find suppliers, send RFQs and compare quotes, with a read-only default and explicit confirmation for anything that e-mails suppliers. Demo backend with fictional data.
`Python` `MCP` `FastMCP` `Claude`

**[Etüt Platformu](https://etut-platformu.vercel.app)**: multi-school study-session booking and academic tracking web app with six user roles, built and launched solo. · [Source](https://github.com/erimyararbas/etut-platformu)
`Next.js` `TypeScript` `Supabase (Postgres)` `Playwright` `Vercel`

### Toolbox

- **AI:** Claude API and Agent SDK, MCP, Gemini API, RAG, embeddings, pgvector, tool use, structured output, evals, guardrails
- **Backend and data:** Python, SQL, TypeScript, FastAPI, PostgreSQL, BigQuery, dbt
- **Cloud:** Google Cloud (Cloud Run, BigQuery, Cloud SQL), Docker, Terraform

### Contact

[LinkedIn](https://www.linkedin.com/in/erimyararbas) · erimyararbas@gmail.com
