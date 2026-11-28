## Hi, I'm Teja

I'm Sai Tejeshwar, an AI engineer at Random Walk AI, based in Hyderabad. I've been here about two and a half years. Most of my time goes into taking AI systems from "works on my laptop" to running in production, and a lot of the job is debugging them when they break.

I'm looking for AI engineer, LLM evaluation and Python / full-stack AI roles. Open to remote contract work too.

### Things I've worked on

Most of this is company or client work, so the code isn't public. Here's what I did on each.

**Computer vision for stadiums and city traffic.** We run a real-time CV platform (YOLO, VLMs, Frigate, FastAPI) with around 15 services. I handled getting it into production on a 5-node GPU cluster, including the live rollouts at IPL stadiums. That meant writing the Docker/PM2 deploy setup and the node topology scripts, splitting compute across L4 GPUs, pinning CUDA dependencies so things stopped breaking, and writing checks that run before and after a deploy.

**Voice cloning for an AI-generated Mahabharat series (Disney+ Hotstar).** I fine-tuned TTS and voice-cloning models in PyTorch and set up serverless training and inference APIs on Runpod and AWS.

**Knowledge Nudge.** It's a multi-tenant learning platform where an LLM generates assessments and sends nudges over email, WhatsApp and Teams. I was one of the main contributors, and I also did the Docker, docker-compose and GitHub Actions setup.

**Price tracking for a consumer electronics brand.** Scrapers (Python + Playwright) that pull prices, offers, EMI and stock from marketplaces a few times a day. I also wrote the effective-price logic, the scheduled pipeline, and a chatbot that answers questions over the data.

**LLM evaluation.** I've built eval pipelines for LLM outputs, and written long coding tasks with fail-to-pass / pass-to-pass tests, built so a model can't game them.

### Stack

- Python, TypeScript, SQL, C++
- PyTorch, LangChain, pgvector, RAG, YOLO, VLMs, TTS
- FastAPI, Next.js, PostgreSQL, Redis, Playwright
- Docker, PM2, GitHub Actions, AWS, Runpod

### Working on now

A document Q&A project with RAG. I'm building the evaluation part first, so I can show retrieval numbers instead of just saying it works. After that, a small harness for comparing LLMs and prompts. Both will be public here.

### Background

B.Tech CSE from IIITDM Kancheepuram. Before Random Walk, I did ML internships at HCLTech and Neoware. Codeforces Expert, 3★ on CodeChef.

You can reach me at samasai09876@gmail.com
