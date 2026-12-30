<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img alt="Bhagirath Parmar, Python Developer, Generative AI and LLM applications. An agent loop runs beside the name: plan, retrieve, act, evaluate, retry." src="./assets/hero-light.svg" width="100%">
</picture>

I build and run Generative AI applications end to end: agents, RAG and test-driven LLM evaluation, plus the services and infrastructure they run on.

**Open to** Python and Generative AI roles, remote or with relocation. Available immediately.

## Building now

The code for these is private. I'm happy to walk through any of them.

### IndiPulse

Indian IPO research in plain English, Hindi and Gujarati. Live and invite-only.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/indipulse-dark.svg">
  <img alt="IndiPulse has two feeds that meet in one web app. Live data: exchanges (NSE, BSE, SEBI), async workers every 5 minutes, SQLite with 230+ IPOs. AI research: the prospectus, Claude API summaries and red-flag checks, then figures and quotes verified in code. Both feed a web app in English, Hindi and Gujarati." src="./assets/indipulse-light.svg" width="100%">
</picture>

- Every figure and quote in an AI summary is checked in code against the prospectus before it is shown
- 66 tests gate each deploy, with automatic rollback on a failed health check
- Budgets and rate limits have kept total AI spend under $3 across 480+ calls

<sub>FastAPI · asyncio · SQLite · Claude API · pytest · Docker</sub>

### Agentic Prompt Engineering Platform

A LangGraph agent that turns a rough idea into a tested, structured prompt.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/pipeline-dark.svg">
  <img alt="Seven steps in order: interview, retrieve, design tests, draft, evaluate (a blocking gate), human review (the graph pauses for a person), archive." src="./assets/pipeline-light.svg" width="100%">
</picture>

- Tests come before the draft: normal, edge-case and prompt-injection cases
- Evaluation blocks on failure, using code checks plus a cross-provider LLM judge that must cite evidence
- Human review pauses the graph, and Redis checkpointing resumes it

<sub>LangGraph · LangChain · Pinecone · Redis · LangSmith · Claude, OpenAI and Gemini APIs</sub>

### Self-hosted DevOps platform

28 containers in 14 Docker Compose stacks on Ubuntu Server, run day to day.

- Single sign-on in front of 13 services, and remote access with zero open ports
- Monitoring with push alerts, nightly backups and a disaster-recovery runbook

<sub>Docker Compose · Authentik · Cloudflare · Tailscale · Nginx</sub>

## Open source

| Project | What it is |
| :-- | :-- |
| [Metadata Extraction Agent](https://github.com/bhagirathsinhp/metadata-agent) | FastAPI microservice that turns PDFs, Word files, web pages and YouTube transcripts into structured JSON |
| [DiaCraft](https://github.com/bhagirathsinhp/diacraft-AI-diagram-generator) ([live demo](https://diacraft-ai-diagram-generator.onrender.com)) | MSc dissertation: plain-English requirements in, UML diagrams out |
| [Video streaming platform](https://github.com/bhagirathsinhp/video-streaming-project) | MSc team project of five: Python microservices on AWS, where I built auth, media metadata and watchlists |

## Agent framework labs

| Framework | What's inside |
| :-- | :-- |
| [LangGraph](https://github.com/bhagirathsinhp/LangGraph-Projects) | Sidekick, a worker and evaluator loop with browser tools and memory |
| [OpenAI Agents SDK](https://github.com/bhagirathsinhp/OpenAI-SDK) | A deep research pipeline with planner, search, writer and email agents |
| [CrewAI](https://github.com/bhagirathsinhp/CrewAI-Projects) | Crews for an engineering team, financial research, stock picking and debate |
| [AutoGen](https://github.com/bhagirathsinhp/AutoGen-Projects) | A creator agent that writes and registers new agents at runtime |
| [Fundamentals](https://github.com/bhagirathsinhp/Agentic-Projects) | A Gradio chatbot that answers career questions on my behalf using tool calls |

## Toolbox

| | |
| :-- | :-- |
| **Generative AI** | LangChain · LangGraph · LangSmith · RAG · LLM evaluation · OpenAI, Claude and Gemini APIs |
| **Backend** | Python · FastAPI · Flask · Pydantic · asyncio · SQL · Redis |
| **Cloud and DevOps** | AWS · Docker · GitHub Actions · Cloudflare · Linux · Nginx |
| **Security and testing** | OAuth2 / OIDC single sign-on · TLS · CSRF and CSP · pytest |

## Background

- **MSc Computer Science, Distinction** · University of Dundee · 2024 to 2025
- **Software Engineering Intern** · Computer Science Department, University of Dundee · 2024

## Get in touch

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bhagirathparmar-dev)
[![Email](https://img.shields.io/badge/Email-A85D00?style=flat-square&logo=gmail&logoColor=white)](mailto:bhagi.parmar098@gmail.com)
[![X](https://img.shields.io/badge/X-111111?style=flat-square&logo=x&logoColor=white)](https://x.com/bhagirathsinh__)
