<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg">
  <img alt="Bhagirath Parmar, Python Developer, Generative AI and LLM applications. An agent loop runs beside the name: plan, retrieve, act, evaluate, retry." src="./assets/hero-light.svg" width="100%">
</picture>

I build and run Generative AI applications end to end: LangGraph agents, RAG and test-driven LLM evaluation, plus the FastAPI services, CI/CD and Linux infrastructure they run on. MSc Computer Science with Distinction from the University of Dundee, after a first degree in chemistry.

**Open to** Python and Generative AI roles, remote or with relocation. Available immediately.

## What I'm building now

The code for these is private. I'm happy to walk through any of them.

**IndiPulse** · live, invite-only · `FastAPI` `asyncio` `SQLite` `Claude API` `Docker`<br>
A research app that explains Indian IPOs in plain English, Hindi and Gujarati. Background workers pull NSE, BSE and SEBI data every five minutes, covering 230+ IPOs. Summaries and red-flag checks are written with the Claude API, with every figure and quote verified in code against the prospectus, and budgets and rate limits have kept total AI spend under $3 across 480+ calls. Each push runs 66 tests in an isolated container and rolls back on a failed health check.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/indipulse-dark.svg">
  <img alt="How IndiPulse works: NSE, BSE and SEBI sources, async workers every 5 minutes, SQLite holding 230+ IPOs, budget and rate limits, Claude API summaries and red-flag checks, figures and quotes verified in code against the prospectus, then an invite-only web app in English, Hindi and Gujarati. 66 tests gate every deploy." src="./assets/indipulse-light.svg" width="100%">
</picture>

**Agentic Prompt Engineering Platform** · `LangGraph` `Pinecone` `Redis` `LangSmith`<br>
A LangGraph agent that turns a rough idea into a tested, structured prompt in seven stages, with human-in-the-loop pauses and Redis checkpointing. Normal, edge-case and prompt-injection tests are written before drafting, then graded by code checks and a cross-provider LLM judge that must cite evidence.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/pipeline-dark.svg">
  <img alt="The seven stages of the Agentic Prompt Engineering Platform: interview, retrieve, design tests, draft, evaluate (a blocking gate), human review (a pause with a Redis checkpoint), archive." src="./assets/pipeline-light.svg" width="100%">
</picture>

**Self-hosted DevOps platform** · `Ubuntu Server` `Docker Compose` `Authentik` `Cloudflare` `Tailscale`<br>
28 containers in 14 Compose stacks, with single sign-on in front of 13 services, remote access with zero open ports, monitoring with push alerts, nightly backups and a disaster-recovery runbook.

## Open source on this profile

**[Metadata Extraction Agent](https://github.com/bhagirathsinhp/metadata-agent)** · `FastAPI` `Transformers` `Pydantic` `SQLite`<br>
A microservice that turns PDFs, Word files, web pages and YouTube transcripts into structured JSON: summary, keywords, named entities, language and dates. Includes SSRF-safe URL ingestion, SQLite search, health and metrics endpoints, and tests.

**[DiaCraft](https://github.com/bhagirathsinhp/diacraft-AI-diagram-generator)** · MSc dissertation · `Flask` `OpenAI` `PlantUML` · [live demo](https://diacraft-ai-diagram-generator.onrender.com)<br>
Describe a system in plain English and get UML back. Covers ten diagram types, from class and sequence to ER and deployment, with accuracy improved over the baseline through prompt engineering, fine-tuning and structured testing.

**[Video streaming platform](https://github.com/bhagirathsinhp/video-streaming-project)** · MSc team project of five · `Python` `AWS` `Docker` `GitHub Actions`<br>
A course and video streaming platform built as microservices. I developed the backend services for authentication, media metadata and watchlists, with video on S3, data in DynamoDB and automated test and build runs.

## Agent framework labs

Working code from learning each major agent framework hands-on.

| Framework | What's inside |
| :-- | :-- |
| [LangGraph](https://github.com/bhagirathsinhp/LangGraph-Projects) | Sidekick, a worker and evaluator loop with Playwright browser tools and memory |
| [OpenAI Agents SDK](https://github.com/bhagirathsinhp/OpenAI-SDK) | A deep research pipeline with planner, search, writer and email agents, plus handoffs and an SDR outreach project |
| [CrewAI](https://github.com/bhagirathsinhp/CrewAI-Projects) | Crews for an engineering team, financial research, stock picking and debate |
| [AutoGen](https://github.com/bhagirathsinhp/AutoGen-Projects) | A creator agent that writes and registers new agents on a distributed gRPC runtime |
| [Fundamentals](https://github.com/bhagirathsinhp/Agentic-Projects) | Professionally You, a Gradio chatbot that answers career questions on my behalf using tool calls |

## Toolbox

| | |
| :-- | :-- |
| **Generative AI** | LangChain · LangGraph · LangSmith · RAG · LLM-as-a-judge and adversarial testing · OpenAI, Claude and Gemini APIs · CrewAI · AutoGen · Pinecone |
| **Backend** | Python · FastAPI · Flask · Pydantic · asyncio · REST APIs · SQL · MySQL · SQLite · Redis · JavaScript |
| **Cloud and DevOps** | AWS (S3, DynamoDB) · Docker · Docker Compose · GitHub Actions · Cloudflare |
| **Linux and infrastructure** | Ubuntu Server · Bash · systemd · Nginx · iptables · Tailscale |
| **Security and testing** | OAuth2 / OIDC single sign-on · TLS · CSRF and CSP · pytest |

## Background

- **MSc Computer Science, Distinction** · University of Dundee · 2024 to 2025
- **Software Engineering Intern** · Computer Science Department, University of Dundee · May to Aug 2024<br>Built Python backend services and REST APIs for the department's coursework and assessment portal, with Docker and GitHub Actions.
- **Web Development Tutor** · AFBE-UK Scotland · 2024 to 2025
- **BSc Chemistry** · Bhakta Kavi Narsinh Mehta University · 2019 to 2023

## Get in touch

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/bhagirathparmar-dev)
[![Email](https://img.shields.io/badge/Email-A85D00?style=flat-square&logo=gmail&logoColor=white)](mailto:bhagi.parmar098@gmail.com)
[![X](https://img.shields.io/badge/X-111111?style=flat-square&logo=x&logoColor=white)](https://x.com/bhagirathsinh__)
