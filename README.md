<h1 align="center">Munir Ahmad</h1>

<p align="center">
  <b>Senior Software Engineer · AI / LLM Engineering · Lahore, Pakistan</b><br/>
  Agentic workflows · RAG · MCP · LLM evaluation · Production SaaS
</p>

<p align="center">
  <a href="https://linkedin.com/in/munirahmad9959">linkedin</a> ·
  <a href="https://medium.com/@munirahmad9959">medium</a> ·
  <a href="https://dev.to/munirahmad9959">dev.to</a> ·
  <a href="mailto:mughalmunir6224@gmail.com">email</a>
</p>

Senior Software Engineer with 6+ years of production experience across AI/LLM engineering, full-stack development and cloud delivery. I build agentic workflows with LangGraph, RAG pipelines with vector databases and reciprocal rank fusion, MCP server interfaces, and LLM evaluation suites with Promptfoo, on top of production systems in Python, FastAPI, Django and Laravel. I ship end-to-end (backend, frontend, schema design, integrations, CI/CD) for international clients in Costa Rica, Australia and Germany.

---

## Currently

- 🟢 **Senior Software Engineer** at Innovaxel Private Limited (Sep 2024 – present)
- 🧠 Leading production LLM-powered SaaS platforms: multi-step agentic workflows, tool calling and structured outputs via the OpenAI and Anthropic APIs
- 🔎 Designing hybrid RAG pipelines that combine embedding-based vector search with full-text retrieval, fused with reciprocal rank fusion, metadata filtering and reranking
- 🧰 Building MCP servers that give LLM agents codebase context (file trees, symbols, test results) for repository investigation, code review and test generation
- ✅ Running Promptfoo evaluation suites across model versions before every release to catch quality drift early

---

## What I Work On

| Area | What I do | Tools |
|---|---|---|
| **Agentic AI** | Multi-step workflows with tool calling and structured outputs | `LangGraph` `OpenAI API` `Anthropic API` `MCP` |
| **Retrieval / RAG** | Hybrid retrieval: embedding-based vector search plus full-text, with metadata filtering, reranking and rank fusion | `Qdrant` `Pinecone` `Weaviate` `PostgreSQL/pgvector` `RRF` `embeddings` |
| **LLM Evaluation** | Regression suites across prompts and model versions | `Promptfoo` `Playwright` |
| **Inference APIs** | Async, streaming, queue-backed model serving | `FastAPI` `Arq` `Celery` `Hugging Face` `scikit-learn` |
| **Product Engineering** | Chat, retrieval and agent-execution interfaces | `Next.js` `React` `TypeScript` |
| **Platform** | IaC, CI/CD and observability | `Terraform` `Docker` `GitHub Actions` `AWS` `ELK` `Prometheus` `Grafana` |

---

## Open Source

**[id-atlas](https://github.com/munirahmad9959/id-atlas)** — Author. Self-hosted, local-first OCR for identity documents. Upload front and back photos, get one structured result with per-field confidence and reasons a human should double-check. Runs on CPU only, so compliance-sensitive teams never send documents to third-party APIs. Verifies MRZ check digits (ICAO 9303) and cross-checks PDF417 barcodes against printed fields; Costa Rican documents today, other countries are one small module away. Apache-2.0, CI-tested.
`Python` `FastAPI` `OCR` `ONNX Runtime`

**[agentcheck](https://github.com/DhanushNehru/agentcheck)** — Contributor. Scanner that finds hidden prompt-injection attacks in AI coding-agent config files (`CLAUDE.md`, `AGENTS.md`, `.cursor/rules`, MCP configs).
Merged: [#12 `--diff <ref>`](https://github.com/DhanushNehru/agentcheck/pull/12) scans only changed agent config files · [#13 `--staged`](https://github.com/DhanushNehru/agentcheck/pull/13) scans only git-staged files, for pre-commit use
`Node.js` `CLI` `Security`

---

## Production Work

> Full case studies on my [portfolio](https://munirahmad9959.vercel.app).

**Necesito Un** — Bilingual (EN/ES) two-sided marketplace for skilled professionals in Costa Rica. REST API with 120+ endpoints on a 45+ table PostgreSQL/PostGIS schema, location-based matching, a full job lifecycle from urgent dispatch to reviews, ONVO 3-D Secure subscription billing (trials, prorated upgrades, refunds, signature-verified webhooks), OCR-assisted professional verification (via id-atlas), Reverb real-time notifications and FCM push, a 27-resource Filament admin panel and 900+ Pest tests.
`Laravel` `Flutter` `PostgreSQL` `PostGIS` `Reverb` `Filament`

**[QueMoncho](https://quemonchamos.com)** — Multi-role food-delivery platform for Costa Rica serving customers, restaurants and riders. Redesigned a 40+ table schema and shipped a 130+ endpoint REST API; cut order and rider-location updates from seconds to sub-second with Reverb WebSockets; PowerTranz 3-D Secure payments with void/refund/capture reconciliation; PayPal recurring billing with signature-verified webhooks.
`Flutter` `Laravel` `PostgreSQL` `Reverb` `Firebase` `Filament`

**[Advance Alloy Wheel Repairs](https://advancedalloys.com.au)** — Business-management platform for an Australian automotive company, replacing WorkflowMax, HubSpot CRM and Asana. Migrated 34,000+ jobs, 37,000+ invoices and 4,400+ customers with zero data loss and cut manual invoicing effort ~80% through Xero API automation and webhook-driven reconciliation.
`Django` `React` `PostgreSQL` `Celery` `AWS` `Xero API`

**[AI Comic Book Platform](https://brainbook-verlag.de)** — Turns customer photos into a personalized 11-page comic for a German publishing house, using Gemini multimodal generation with context-chaining to preserve character identity across 10 scenes. Includes A3 print PDF assembly and the full order flow.
`React` `TypeScript` `Gemini API` `Firebase`

**[Uniball](https://uniball.com.au)** — Custom WooCommerce catalog and brand site for a pen and stationery brand: hierarchical product-codes plugin, color-swatch variations with AJAX galleries and live search.
`WordPress` `WooCommerce` `PHP` `AJAX`

**Recruita** — AI-powered HR and recruitment platform (final year project). ML resume screening that embeds CVs and job descriptions into a shared vector space, plus an LLM HR assistant with tool-calling access to payroll, leave, attendance and candidate data.
`Django` `Next.js` `Python` `ML`

---

## Writing

Practical engineering guides from real projects, on [Medium](https://medium.com/@munirahmad9959) and [dev.to](https://dev.to/munirahmad9959).

- [Fix Microsoft 365 SMTP 535 5.7.3: Send Laravel Email with Microsoft Graph](https://medium.com/@munirahmad9959/microsoft-365-smtp-535-5-7-3-microsoft-graph-3b3dc62001b5) — Oct 2026
- [Fastlane for Flutter: Complete Local Setup for iOS and Android Deployments](https://medium.com/@munirahmad9959/flutter-fastlane-local-setup-ios-android-ef38b9d3a87d) — Sep 2026
- [Secure Swagger & ReDoc in Django REST Framework with DRF Spectacular](https://medium.com/@munirahmad9959/secure-swagger-redoc-in-django-rest-framework-with-drf-spectacular-best-practices-for-api-36da19824f9d) — Dec 2025

<p align="center">
  <a href="https://medium.com/@munirahmad9959">
    <img src="https://img.shields.io/badge/View%20all%20articles-Medium-000000?style=for-the-badge&logo=medium&logoColor=white" alt="View all articles on Medium" />
  </a>
</p>

---

## Languages & Tools

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=python,php,js,ts,dart,cpp,postgres,mysql,mongodb,redis&theme=dark&perline=10" /><br/>
    <img src="https://skillicons.dev/icons?i=fastapi,django,laravel,react,nextjs,flutter,nodejs,tailwind,firebase,wordpress&theme=dark&perline=10" /><br/>
    <img src="https://skillicons.dev/icons?i=aws,docker,terraform,nginx,githubactions,prometheus,grafana,git,linux&theme=dark&perline=10" />
  </a>
</p>

<p align="center">
  <b>AI & LLM</b><br/>
  <img src="https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/Anthropic-D97757?style=flat-square&logo=anthropic&logoColor=white" alt="Anthropic" />
  <img src="https://img.shields.io/badge/Google%20Gemini-4285F4?style=flat-square&logo=googlegemini&logoColor=white" alt="Google Gemini" />
  <img src="https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/MCP-000000?style=flat-square&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol" />
  <img src="https://img.shields.io/badge/Hugging%20Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/ONNX%20Runtime-005CED?style=flat-square&logo=onnx&logoColor=white" alt="ONNX Runtime" /><br/>
  <img src="https://img.shields.io/badge/RAG-4B5563?style=flat-square" alt="RAG" />
  <img src="https://img.shields.io/badge/pgvector-336791?style=flat-square&logo=postgresql&logoColor=white" alt="pgvector" />
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=flat-square&logo=qdrant&logoColor=white" alt="Qdrant" />
  <img src="https://img.shields.io/badge/Pinecone-000000?style=flat-square&logo=pinecone&logoColor=white" alt="Pinecone" />
  <img src="https://img.shields.io/badge/Weaviate-3B6E3B?style=flat-square&logo=weaviate&logoColor=white" alt="Weaviate" />
  <img src="https://img.shields.io/badge/Promptfoo-6D28D9?style=flat-square" alt="Promptfoo" />
  <img src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white" alt="Playwright" />
</p>

---

## Stats

<div align="center">
  <img width="400" src="https://github-readme-stats.vercel.app/api?username=munirahmad9959&count_private=true&show_icons=true&theme=react&rank_icon=github&border_radius=10" alt="GitHub Stats" />
  <img width="300" src="https://github-readme-stats.vercel.app/api/top-langs/?username=munirahmad9959&hide=HTML&langs_count=8&layout=compact&theme=react&border_radius=10" alt="Top Languages" />
</div>

---

## Certifications

**IBM AI Engineering** · **IBM Generative AI Engineering** · **IBM Full Stack Software Developer** — Coursera / IBM

---

<p align="center"><i>Open to AI engineering and senior software engineering roles. Let's build something good.</i></p>
