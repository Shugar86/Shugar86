<picture>
  <img src="assets/profile-hero.svg" alt="Shugar86 — Ideas, made usable." width="100%">
</picture>

**English** · [Русский](README.ru.md)

# AI Engineer · LLM/RAG · Automation

I’m **Shugar86**, an independent developer of applied AI systems. I connect models to tools, documents and workflows: from MCP connectors and agent state to knowledge retrieval, background jobs and user interfaces.

Below are my open-source projects, concrete engineering decisions and links to verification. I build with AI tools, make architectural decisions, review changes and take responsibility for the result.

[Vids Studio](#vids-studio) · [My Agent](#my-agent) · [REVERSCAD](#reverscad) · [Other projects](#other-projects) · [How I work](#how-i-work)

## Vids Studio

### MCP integration between Codex / Claude Code and Google Vids

**[v0.4.0 preview](https://github.com/Shugar86/vids-studio/releases/tag/v0.4.0)** · Windows · macOS · Linux · MIT

A local MCP connector, Python native host and Chrome extensions let an agent work in an explicitly attached Google Vids document. The edited video stays editable in its original editor.

- Separate document sessions and queues, with one task owner per document.
- Durable unknown operation outcomes and state reconciliation before continuing.
- Parallel workload limits and a local dashboard controlling new commands.
- Separate export-job processes, technical MP4 verification with FFmpeg/ffprobe and reproducible archives for two clients.

**Stack:** JavaScript / Node.js, MCP, Python, Chrome Extension, SQLite, FFmpeg.

[MCP server](https://github.com/Shugar86/vids-studio/blob/c90dd99c28831ff5d92a02715be73c1defbbe78d/server/index.mjs) · [Document coordination](https://github.com/Shugar86/vids-studio/blob/c90dd99c28831ff5d92a02715be73c1defbbe78d/native/fleet.py) · [Passing CI for reviewed main](https://github.com/Shugar86/vids-studio/actions/runs/40018770012) · [Installation](https://github.com/Shugar86/vids-studio/blob/main/docs/en/platforms.md)

<p>
  <a href="https://shugar86.github.io/vids-studio/">
    <img src="assets/sasha-and-the-lamp-v5.jpg" alt="Sasha and the lamp — Vids Studio demo" width="240">
  </a>
</p>

**[Watch Sasha and the lamp · Claude v5](https://shugar86.github.io/vids-studio/)** — a public 45.5-second demo assembled in Google Vids.

**Status:** preview. CI covers both profiles on Linux and separate native scenarios on Windows/macOS. Live Google Vids acceptance of the automated export workflow remains a separate task. New montage helpers and the series-plan validator in `main` are not yet included in the published v0.4.0 ZIP files. [Verification boundaries](https://github.com/Shugar86/vids-studio/blob/c90dd99c28831ff5d92a02715be73c1defbbe78d/docs/en/testing.md) · [Changes since the release](https://github.com/Shugar86/vids-studio/blob/c90dd99c28831ff5d92a02715be73c1defbbe78d/CHANGELOG.md)

## My Agent

### Modular AI agents and workflow automation

**[Open repository](https://github.com/Shugar86/my-agent)**

The platform assembles an agent from its role, skills, tools and memory. Implemented components include subagent orchestration, an asynchronous LLM gateway with retry/fallback/streaming, SQLite/PostgreSQL conversation history and ChromaDB retrieval with source metadata.

For processes, it includes a custom DAG executor with conditions, error handling and retries, a Redis queue that recovers unfinished jobs, and a React Flow visual editor. Code execution has Docker isolation and resource limits.

**Stack:** Python, FastAPI, React / TypeScript, PostgreSQL, Redis, ChromaDB, Docker.

[Orchestrator](https://github.com/Shugar86/my-agent/blob/c0f440e8eab6eba4c9e156a3c41ace8f21928180/core/orchestrator.py) · [LLM gateway](https://github.com/Shugar86/my-agent/blob/c0f440e8eab6eba4c9e156a3c41ace8f21928180/core/llm_gateway.py) · [Retrieval](https://github.com/Shugar86/my-agent/blob/c0f440e8eab6eba4c9e156a3c41ace8f21928180/tools/vector_db.py) · [Workflow executor](https://github.com/Shugar86/my-agent/blob/c0f440e8eab6eba4c9e156a3c41ace8f21928180/core/workflow/executor.py)

**Status:** platform prototype. Source and tests are public; the reviewed CI has failing Python and demo-e2e checks. [CI result](https://github.com/Shugar86/my-agent/actions/runs/28405879403).

## REVERSCAD

### 3D scan processing and CAD geometry reconstruction

**[Open repository](https://github.com/Shugar86/reverscad)**

A research pipeline from STL through geometric primitives and sections to CAD operations and STEP. Implemented components include RANSAC detection, parameter refinement, profile extraction, an interactive operation tree, an API and a 3D interface.

A separate module compares source and reconstructed geometry using max/mean/RMS deviation. This makes it possible to distinguish a generated file from an acceptable model.

**Stack:** Python, NumPy, SciPy, trimesh, build123d, FastAPI, React / Three.js.

[Pipeline](https://github.com/Shugar86/reverscad/blob/881a185e5b03d008685adc150559b3adfd1f0fb9/reverse_engineering_app/pipeline.py) · [Interactive reconstruction](https://github.com/Shugar86/reverscad/blob/881a185e5b03d008685adc150559b3adfd1f0fb9/reverse_engineering_app/geomagic_pipeline.py) · [Deviation analysis](https://github.com/Shugar86/reverscad/blob/881a185e5b03d008685adc150559b3adfd1f0fb9/cad_engine/deviation_analyzer.py)

**Status:** R&D prototype. The saved benchmark does not yet demonstrate passing the tolerance check; reconstruction accuracy needs further work. [Report](https://github.com/Shugar86/reverscad/blob/881a185e5b03d008685adc150559b3adfd1f0fb9/output/benchmark_report.json).

## Other projects

- **[PriceDesk](https://github.com/Shugar86/ecommerce-price-analytics)** — an educational B2B analytics project: price-list normalization, source-quality tracking, fuzzy candidates that preserve analyst decisions, and price anomalies. [Data processing implementation](https://github.com/Shugar86/ecommerce-price-analytics/blob/b0a4a950c04066a70b3aa12a89d27723a452114b/app/collectors/normalized_io.py). Cost of goods is simulated in the analytical model; [reviewed CI needs fixes](https://github.com/Shugar86/ecommerce-price-analytics/actions/runs/28402538050).
- **[Methodist Agent](https://github.com/Shugar86/methodist-agent)** — a prototype assistant for educational documents: task planning, DOCX/XLSX/PPTX templates, Word COM and fallback file-creation methods. [Planner](https://github.com/Shugar86/methodist-agent/blob/481b6f85717d98f17acf5c037d03561baaf36889/src/core/orchestrator.py) · [Document operations](https://github.com/Shugar86/methodist-agent/blob/481b6f85717d98f17acf5c037d03561baaf36889/src/agents/document_specialist.py).

## How I work

**From a task to a system.** Understand what a person needs to do, then design the tools, state, data and error handling around that action.

**AI participates in development.** I use models for implementation, exploration and review, checking architecture and results against code, artifacts and reproducible scenarios.

**Match verification to the claim.** A passing build, a working component and acceptance of a complete user workflow are separate results. Project descriptions preserve those boundaries.

- **[VibeCraft](https://github.com/Shugar86/vibecraft-manifest)** — philosophy and engineering principles for human–model collaboration, concrete case studies and behavior formats. Documentation and schemas; RU / EN.
- **[AI Pair Programming](https://github.com/Shugar86/ai-pair-programming-guide)** — a practical course on working with an AI developer: task framing, changes, review, Git and multiple agents. RU / EN.

Interested in remote **AI Engineer, LLM/RAG and automation** work: model integration, agent tools, knowledge bases and workflows with clear outcomes.

---

[All public repositories](https://github.com/Shugar86?tab=repositories) · [Discuss public projects](https://github.com/Shugar86/Shugar86/issues) · [На русском](README.ru.md)

<sub>Description checked against source code and available verification results on 16 December 2026. Implementation links are pinned to the reviewed commits.</sub>
