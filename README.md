# Bharanitharan K R

<p align="center">
  <a href="https://portfolio-bt.vercel.app">
    <img src="https://res.cloudinary.com/superfolio/image/upload/v1620689979/68747470733a2f2f692e70696e696d672e636f6d2f6f726967696e616c732f63362f33332f63322f63363333633230656465383266306530636564376435373064626533613166332e676966_yjuh2s.gif" width="100%" alt="Bharanitharan's portfolio banner" />
  </a>
</p>

<h3 align="center">Founder & CTO · Full-Stack Engineer · AI Product Builder · Creative Technologist</h3>

<p align="center">I build products, engineer intelligent systems, create developer tools, and explore interactive 3D experiences.</p>

<p align="center">
  <a href="https://portfolio-bt.vercel.app">Portfolio</a> ·
  <a href="https://github.com/bharanitharankr">GitHub</a> ·
  <a href="https://www.linkedin.com/in/bharanitharan-k-r-b53134259">LinkedIn</a> ·
  <a href="https://www.behance.net/bharanitharan5">Behance</a> ·
  <a href="mailto:bharani007bm@gmail.com">Email</a>
</p>

<p align="center">
  <a href="#what-im-building-now">Building now</a> ·
  <a href="#my-organizations">Organizations</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#ace-projects">Ace projects</a> ·
  <a href="#github-insights">Insights</a> ·
  <a href="#lets-connect">Connect</a>
</p>

---

## About Me

Hi, I'm **Bharanitharan K R**. I turn ideas into products people use.

<table>
  <tr>
    <td><code>whoami</code></td>
    <td>Curious by default, stubborn about quality, happiest when building</td>
  </tr>
  <tr>
    <td><code>role</code></td>
    <td>Founder &amp; CTO at <b>Young Frames</b> · Software Engineer @ <b>Coloumb</b></td>
  </tr>
  <tr>
    <td><code>flow</code></td>
    <td><code>while (true) { think() → architect() → build() → deploy() → refactor() }</code></td>
  </tr>
  <tr>
    <td><code>mindset</code></td>
    <td>Never settle for small. If it can be better, it isn't done</td>
  </tr>
</table>

**Vision:** To create things that truly matter to the people who use them, so everyone gets the experience they need.

[View My Portfolio](https://portfolio-bt.vercel.app) · [Experience Folder](https://drive.google.com/drive/folders/1sOk-TaXowDnSuU8Pzfrk6lIHHhEpT-Gq)

---

## What I'm Building Now

<p align="center">
  <a href="https://github.com/novajs-org/NovaJS">
    <img src="https://raw.githubusercontent.com/novajs-org/NovaJS/main/assets/banner.png" width="560" alt="NovaJS" />
  </a>
</p>

<p align="center">
  <b>A fine-grained reactive UI framework.</b><br />
  JSX compiles to real DOM, components run once, and only the code that reads changed state runs again.
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@nova_js/core"><img src="https://img.shields.io/npm/v/@nova_js/core?style=for-the-badge&label=%40nova_js%2Fcore&labelColor=0D1117&color=D08C05" alt="npm version" /></a>
  <a href="https://github.com/novajs-org/NovaJS"><img src="https://img.shields.io/badge/Source-0D1117?style=for-the-badge&logo=github&logoColor=00FFFF" alt="NovaJS source" /></a>
  <a href="https://gullstone-light.vercel.app"><img src="https://img.shields.io/badge/Play%20the%20demo%20game-0D1117?style=for-the-badge&logo=threedotjs&logoColor=00FFFF" alt="Play Gullstone Light, a game built with NovaJS" /></a>
  <a href="https://github.com/novajs-org/novajs-perf"><img src="https://img.shields.io/badge/Benchmarks-0D1117?style=for-the-badge&logo=speedtest&logoColor=00FFFF" alt="NovaJS benchmarks" /></a>
</p>

### Results against React 19

<table align="center" width="100%">
  <tr>
    <td align="center" width="33%"><h2>8.3× faster</h2><sub>updating 1 value in a 1,000-value panel</sub></td>
    <td align="center" width="33%"><h2>5.8× smaller</h2><sub>counter app: 11.7 kB vs 67.5 kB, gzipped</sub></td>
    <td align="center" width="33%"><h2>3.3 µs</h2><sub>of CPU per frame inside a live WebGL game</sub></td>
  </tr>
</table>

Median time per frame to update the panel, lower is better:

| Values changed per frame | NovaJS | React 19 | NovaJS is | Vanilla DOM (the floor) |
| :-- | --: | --: | --: | --: |
| 1 | **0.030 ms** | 0.250 ms | **8.3× faster** | 0.010 ms |
| 100 | **0.070 ms** | 0.370 ms | **5.3× faster** | 0.030 ms |
| All 1,000 | **0.340 ms** | 0.825 ms | **2.4× faster** | 0.150 ms |

<sub>Each framework's fastest variant. Apple M3, headless Chromium 161, production builds, React without the React Compiler. JavaScript time only. <a href="https://github.com/novajs-org/novajs-perf">Method, raw data and caveats</a>.</sub>

<details>
<summary><b>See the full benchmark chart</b></summary>
<br />
<p align="center">
  <a href="https://github.com/novajs-org/novajs-perf">
    <img src="https://raw.githubusercontent.com/novajs-org/novajs-perf/main/images/detail-1-update-cost.png" width="620" alt="Bar chart of update cost per frame for NovaJS, React and vanilla DOM at 1, 100 and 1,000 changed values" />
  </a>
</p>
</details>

**Try it**

```sh
npm create novajs@latest my-app
```

**What's inside:** signals and stores · streaming SSR and hydration · server functions · typed router · native JSX compiler in Rust

---

## My Organizations

<table width="100%">
  <tr>
    <td align="center" valign="top" width="12%"><br /><a href="https://github.com/novajs-org"><img src="https://github.com/novajs-org.png?size=120" width="60" alt="" /></a></td>
    <td valign="top">
      <h3><a href="https://github.com/novajs-org">NovaJS</a></h3>
      <b>Fine-grained reactive UI runtime with a native Rust compiler. No virtual DOM, no re-renders.</b><br /><br />
      A Rust compiler on the Oxc parser lowers JSX to direct DOM operations and ships as N-API binaries for macOS, Linux and Windows, plus a WASI build. At runtime, a signal graph batches writes and re-runs only the computations that read what changed. Async, optimistic updates and proxy-based stores are part of the same graph. On the server: streaming SSR with hydration, server functions over a Seroval streaming codec, and a typed router.<br /><br />
      ⚡ <b>1 of 1,000 live values updated in 0.030 ms, 8.3× faster than React 19</b><br /><br />
      <code>Rust</code> <code>Oxc</code> <code>N-API</code> <code>WASI</code> <code>TypeScript</code> <code>Signals</code> <code>Streaming SSR</code> <code>Hydration</code> <code>Server functions</code> <code>Seroval</code> <code>Vite</code> <code>Babel</code> <code>Turborepo</code><br /><br />
      <sub><a href="https://github.com/novajs-org/NovaJS">Framework</a> · <a href="https://novajs-site.vercel.app/docs">Docs</a> · <a href="https://github.com/novajs-org/novajs-perf">Benchmarks</a></sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top"><br /><a href="https://github.com/novaBT-labs"><img src="https://github.com/novaBT-labs.png?size=120" width="60" alt="" /></a></td>
    <td valign="top">
      <h3><a href="https://github.com/novaBT-labs">novaBT labs</a></h3>
      <b>Infrastructure for AI agents: tracing, code graphs, document pipelines and local knowledge.</b><br /><br />
      <b><a href="https://github.com/novaBT-labs/Tracewise">Tracewise</a></b>: OpenTelemetry spans over gRPC into async Rust (Actix Web, Tokio, Tonic), queued through RabbitMQ into columnar ClickHouse, with Quickwit full-text search and SQL over traces.<br />
      <b><a href="https://github.com/novaBT-labs/BHgraph">BHGraph</a></b>: Tree-sitter WASM grammars parse a repo into a SQLite symbol and call graph, with synthesized edges for routes, React state and event emitters, served over MCP.<br />
      <b><a href="https://github.com/novaBT-labs/Jev-Docs">JevDocs</a></b>: layout-aware local OCR, calibrated boundary probabilities, then a deterministic splitter that maps every page exactly once and hashes exports with SHA-256.<br />
      <b><a href="https://github.com/novaBT-labs/Sedge-">Sedge</a></b>: a Go kernel over block-level ASTs, with atomic file writes, a rebuildable SQLite FTS5 index, S3 and WebDAV sync, and MCP access.<br />
      <b><a href="https://github.com/novaBT-labs/Agent-Skills">Agent Skills</a></b>: versioned <code>SKILL.md</code> playbooks for UI, Three.js and game work in Claude, Codex and Cursor.<br /><br />
      ⚡ <b>Up to 81% fewer agent tool calls with BHGraph · 6.4× faster document splitting with JevDocs</b><br /><br />
      <code>Rust</code> <code>Go</code> <code>TypeScript</code> <code>Python</code> <code>OpenTelemetry</code> <code>gRPC</code> <code>ClickHouse</code> <code>RabbitMQ</code> <code>Quickwit</code> <code>Tree-sitter</code> <code>WebAssembly</code> <code>SQLite FTS5</code> <code>MCP</code> <code>RAG</code>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top"><br /><a href="https://github.com/novanote-app"><img src="https://github.com/novanote-app.png?size=120" width="60" alt="" /></a></td>
    <td valign="top">
      <h3><a href="https://github.com/novanote-app">NovaNote</a></h3>
      <b>Self-hosted team workspace: chat, issue tracking, collaborative docs, HR and AI on one data model.</b><br /><br />
      Built on the open-source <a href="https://github.com/hcengineering/platform">Huly platform</a>. Every feature is a plugin over a shared transactional model, so a message, an issue and a document can reference each other directly. Documents merge concurrent edits with Yjs CRDTs, calls run over LiveKit WebRTC, events stream through Redpanda, and Elasticsearch indexes content across modules. CockroachDB holds the data, MinIO stores files, and it deploys with Docker Compose, Kubernetes or Helm.<br /><br />
      ⚡ <b>One deployable stack in place of separate chat, tracker, docs and HR tools</b><br /><br />
      <code>Svelte</code> <code>TypeScript</code> <code>Node.js</code> <code>Yjs CRDT</code> <code>ProseMirror</code> <code>WebSockets</code> <code>LiveKit</code> <code>Redpanda</code> <code>Elasticsearch</code> <code>CockroachDB</code> <code>MinIO</code> <code>Electron</code> <code>Docker</code> <code>Helm</code><br /><br />
      <sub><a href="https://github.com/novanote-app/NovaNote-LIVE-SERVICE">Platform source</a> · <a href="https://github.com/novanote-app/Novanote-Cloud">Self-hosting</a></sub>
    </td>
  </tr>
</table>

---

## Tech Stack

<table align="center" width="100%">
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>Frontend Frameworks</h3>
      <img src="./assets/stack/frontend.svg" alt="Frontend Frameworks icons" />
      <br />
      <sub>NovaJS · React · Next.js · Vue · Angular · Svelte · Expo · HTML · CSS · JavaScript · TypeScript · Vite · Electron · TanStack Query</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>UI, Styling &amp; 3D</h3>
      <img src="./assets/stack/ui-3d.svg" alt="UI, Styling &amp; 3D icons" />
      <br />
      <sub>SCSS · Tailwind CSS · Bootstrap · Material UI · shadcn/ui · Radix UI · PrimeNG · styled-components · Framer Motion · GSAP · Three.js · React Three Fiber · Blender · Recharts</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>Design &amp; Prototyping</h3>
      <img src="./assets/stack/design.svg" alt="Design &amp; Prototyping icons" />
      <br />
      <sub>Figma · Photoshop · Illustrator · Adobe XD · After Effects · Blender · Canva · Notion</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>Backend &amp; Database</h3>
      <img src="./assets/stack/backend.svg" alt="Backend &amp; Database icons" />
      <br />
      <sub>Node.js · NestJS · Express · TypeScript · Python · FastAPI · Rust · MongoDB · Redis · Firebase · MySQL · PostgreSQL · GraphQL · Prisma · TypeORM</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>Streaming &amp; Queues</h3>
      <img src="./assets/stack/streaming.svg" alt="Streaming &amp; Queues icons" />
      <br />
      <sub>Apache Kafka · Redpanda · BullMQ · Apache Spark · Redis Streams</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>Search &amp; Retrieval</h3>
      <img src="./assets/stack/search.svg" alt="Search &amp; Retrieval icons" />
      <br />
      <sub>Elasticsearch · OpenSearch · Qdrant · Pinecone · Weaviate · Milvus · pgvector · LanceDB · Chroma · Meilisearch · Algolia · HNSW / Filtering · Hybrid Fusion (RRF)</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>Deployment &amp; DevOps</h3>
      <img src="./assets/stack/devops.svg" alt="Deployment &amp; DevOps icons" />
      <br />
      <sub>Vercel · AWS · Azure · GCP · Linux · Docker · Kubernetes · Nginx · Git · GitHub · GitLab · Netlify · Cloudflare</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>Cloud, Monitoring &amp; CI/CD</h3>
      <img src="./assets/stack/monitoring.svg" alt="Cloud, Monitoring &amp; CI/CD icons" />
      <br />
      <sub>Jenkins · GitHub Actions · AWS · GCP · Datadog · Prometheus · Nginx · Docker</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>AI &amp; Agents</h3>
      <img src="./assets/stack/ai-agents.svg" alt="AI &amp; Agents icons" />
      <br />
      <sub>LangChain · LangGraph · Mastra · MCP · Langfuse · TensorFlow · OpenCV · Headless Agent Canvases · Event Reducers · Approval Gates · RAG · Embeddings · LLM Evaluation</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>Workflows &amp; Automation</h3>
      <img src="./assets/stack/workflows.svg" alt="Workflows &amp; Automation icons" />
      <br />
      <sub>Temporal (Durable Executions) · Apache Airflow · Kestra · Python · Bash · PowerShell</sub>
    </td>
  </tr>
  <tr>
    <td align="center" valign="top" width="50%">
      <h3>Testing &amp; Performance</h3>
      <img src="./assets/stack/testing.svg" alt="Testing &amp; Performance icons" />
      <br />
      <sub>Jest · Vitest · Cypress · Selenium · Webpack · Babel · Lighthouse · Bundle Optimization</sub>
    </td>
    <td align="center" valign="top" width="50%">
      <h3>API, Tools &amp; Productivity</h3>
      <img src="./assets/stack/api-tools.svg" alt="API, Tools &amp; Productivity icons" />
      <br />
      <sub>Postman · Swagger · Notion · Slack · Figma · Discord · Trello · REST APIs · WebSockets · SSE</sub>
    </td>
  </tr>
</table>

---

## Ace Projects

<table width="100%">
  <tr>
    <td valign="top" width="50%">
      <h3>NovaNote</h3>
      <b>Slack, Jira and Confluence in one platform, with HR management and a built-in LLM.</b><br /><br />
      Small teams get Slack-style chat, Jira-style issue tracking and Confluence-style docs in one seamless workflow, with HR and an integrated LLM alongside. Docs sync live through Yjs CRDTs, calls run on LiveKit WebRTC, events stream through Redpanda, and Elasticsearch covers search. Plugin-based modules share one data model, so work moves from chat to issue to doc without switching apps.<br /><br />
      ⚡ <b>Used by 20+ teams and organizations</b><br />
      <sub>Chat, issue tracking, docs, HR and AI, all in one platform</sub><br /><br />
      <code>Svelte</code> <code>TypeScript</code> <code>Node.js</code> <code>TipTap</code> <code>ProseMirror</code> <code>Yjs CRDT</code> <code>Hocuspocus</code> <code>WebSockets</code> <code>LiveKit</code> <code>OpenAI</code> <code>Redpanda</code> <code>Elasticsearch</code> <code>CockroachDB</code> <code>MongoDB</code> <code>MinIO</code> <code>Redis</code> <code>Electron</code> <code>Docker</code>
    </td>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/novaBT-labs/Tracewise">Tracewise</a></h3>
      <b>Observability platform for AI agents, with OpenTelemetry tracing, evals and SQL.</b><br /><br />
      OpenTelemetry-native ingest in async Rust: spans arrive over gRPC, fan out through RabbitMQ and land in columnar ClickHouse. Quickwit indexes span payloads for full-text search, and Valkey handles caching. Query traces with raw SQL or over MCP, replay agent runs as span trees, and gate regressions with evals in CI.<br /><br />
      ⚡ <b>Auto-traces 7+ AI frameworks and SDKs</b><br />
      <sub>LangChain, OpenAI, Anthropic, Gemini and more, self-hosted with one command</sub><br /><br />
      <code>Rust</code> <code>Actix Web</code> <code>Tokio</code> <code>gRPC</code> <code>OpenTelemetry</code> <code>ClickHouse</code> <code>Quickwit</code> <code>PostgreSQL</code> <code>RabbitMQ</code> <code>Valkey</code> <code>Next.js</code> <code>TypeScript</code> <code>Drizzle ORM</code> <code>AI SDK</code> <code>React Flow</code> <code>MCP</code> <code>Docker</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/novaBT-labs/Jev-Docs">JevDocs</a></h3>
      <b>Document splitter that turns mixed PDFs into RAG-ready files with typed AI decisions.</b><br /><br />
      Three-stage pipeline: LiteParse runs local, layout-aware OCR; a typed decision engine emits calibrated class and boundary probabilities; a deterministic splitter maps every page exactly once. Low-margin scores are flagged for review, table grids stay atomic, and exports are SHA-256 verified. No LLM-generated JSON, no blind token chunking.<br /><br />
      ⚡ <b>6.4× faster splitting than the LLM baseline</b><br />
      <sub>210 ms vs 1,352 ms median, with all 10 of 10 test tables kept intact</sub><br /><br />
      <code>Python</code> <code>LiteParse</code> <code>TypeSafe Jev</code> <code>LlamaParse</code> <code>Pydantic</code> <code>FastAPI</code> <code>Typer</code> <code>PDFium</code> <code>pypdf</code> <code>RAG</code> <code>Embeddings</code> <code>Hypothesis</code> <code>pytest</code> <code>uv</code><br /><br /><sub><a href="https://www.linkedin.com/feed/update/urn:li:activity:7511078595197538304/">Write-up</a></sub>
    </td>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/novaBT-labs/BHgraph">BHGraph</a></h3>
      <b>Code intelligence for AI agents: your whole repo as a Tree-sitter graph over MCP.</b><br /><br />
      Tree-sitter WASM grammars parse source into ASTs, then cross-file resolution links symbols, calls and imports into one SQLite graph. Synthesized edges cover what static call graphs miss: route handlers, React state to render, event emitters. A file watcher re-indexes on save, and MCP tools return whole call paths in one round trip.<br /><br />
      ⚡ <b>Up to 81% fewer AI agent tool calls</b><br />
      <sub>4 calls instead of 21 on VS Code (~10k files), 58% fewer on average across 7 codebases</sub><br /><br />
      <code>TypeScript</code> <code>Node.js</code> <code>Tree-sitter</code> <code>WebAssembly</code> <code>SQLite</code> <code>MCP</code> <code>AST</code> <code>Call graphs</code> <code>Static analysis</code> <code>Vitest</code> <code>Astro</code> <code>Cloudflare Workers</code><br /><br /><sub><a href="https://www.npmjs.com/package/bhgraph">npm</a> · <a href="https://www.linkedin.com/feed/update/urn:li:activity:7480910029093797889/">Write-up</a></sub>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h3><a href="https://github.com/novaBT-labs/Sedge-">Sedge</a></h3>
      <b>Local-first knowledge base with block-level docs, a Go kernel and SQLite search.</b><br /><br />
      A Go kernel models documents as block-level ASTs and streams updates to an Electron client over WebSockets. The filesystem is the source of truth: writes are atomic, and SQLite FTS5 is a disposable index rebuilt asynchronously off the write path. Sync runs over S3 or WebDAV, and an MCP server exposes the graph to agents.<br /><br />
      ⚡ <b>A second brain that works offline and talks to your AI</b><br />
      <sub>Write, link and search all your notes on your own machine, then let AI agents use them over MCP</sub><br /><br />
      <code>Go</code> <code>Gin</code> <code>TypeScript</code> <code>Electron</code> <code>SQLite FTS5</code> <code>AST</code> <code>WebSockets</code> <code>MCP</code> <code>S3</code> <code>WebDAV</code> <code>Webpack</code> <code>SCSS</code> <code>Docker</code><br /><br /><sub><a href="https://www.linkedin.com/feed/update/urn:li:activity:7506074675773456385/">Write-up</a></sub>
    </td>
    <td valign="top" width="50%">
      <h3>Frames3D</h3>
      <b>3D component library for the web, built on Three.js, GLSL shaders and Next.js.</b><br /><br />
      Registry-driven catalog of Three.js scenes, GLSL shader backgrounds and Canvas effects. Typed metadata generates the live previews, editable props and code-split client barrels, keeping WebGL out of the server graph. Source ships as SHA-256 verified shards, and Playwright renders every variant headless for thumbnails.<br /><br />
      ⚡ <b>43 interactive 3D components, ready to ship</b><br />
      <sub>Each with live preview, editable props, full source and an AI agent prompt</sub><br /><br />
      <code>Three.js</code> <code>WebGL</code> <code>GLSL</code> <code>Next.js</code> <code>React Server Components</code> <code>TypeScript</code> <code>Tailwind CSS</code> <code>Radix UI</code> <code>shadcn/ui</code> <code>Shiki</code> <code>Playwright</code> <code>tsup</code> <code>Blender</code>
    </td>
  </tr>
  <tr>
    <td valign="top" width="50%">
      <h3>Bharani Farm</h3>
      <b>Interactive crop-circle world in the browser, powered by WebGL and GPU instancing.</b><br /><br />
      GPU-instanced rendering puts the whole field in the scene while custom GLSL shaders animate the stalks on the GPU. Procedural patterns drive the formations, with immersive camera modes for exploring them.<br /><br />
      ⚡ <b>400,000 wheat stalks, animated in real time</b><br />
      <sub>GPU-instanced and shader-driven, right in the browser</sub><br /><br />
      <code>Three.js</code> <code>React Three Fiber</code> <code>drei</code> <code>GLSL</code> <code>WebGL</code> <code>GPU instancing</code> <code>React</code> <code>TypeScript</code> <code>Zustand</code> <code>Framer Motion</code> <code>Vite</code>
    </td>
    <td valign="top" width="50%">
      <h3>Young Frames</h3>
      <b>Product studio that designs, builds and ships web apps with React, Next.js and cloud.</b><br /><br />
      Client products built end to end: discovery, UX flows, tokenized design systems, server-rendered React frontends, typed APIs and cloud deployment. Interaction design and motion are engineered alongside the UI, not added at the end.<br /><br />
      ⚡ <b>Successfully worked with 33+ clients</b><br />
      <sub>One team from first sketch to production: design, frontend, backend and cloud</sub><br /><br />
      <code>React</code> <code>Next.js</code> <code>TypeScript</code> <code>Node.js</code> <code>Tailwind CSS</code> <code>Framer Motion</code> <code>GSAP</code> <code>Three.js</code> <code>Figma</code> <code>Docker</code> <code>Vercel</code> <code>AWS</code>
    </td>
  </tr>
</table>

---

## GitHub Insights

<p align="center">
  <img src="https://streak-stats.demolab.com/?user=bharanitharankr&theme=react&hide_border=true&background=0D1117&ring=00FFFF&fire=00FFFF&currStreakLabel=00FFFF" alt="GitHub contribution streak" />
</p>

<p align="center">
  <a href="https://github.com/bharanitharankr?tab=repositories">
    <img src="https://img.shields.io/badge/Explore-My%20Repositories-0D1117?style=for-the-badge&logo=github&logoColor=00FFFF" alt="Explore repositories" />
  </a>
  <a href="https://github.com/bharanitharankr?tab=activity">
    <img src="https://img.shields.io/badge/Recent-GitHub%20Activity-0D1117?style=for-the-badge&logo=github&logoColor=00FFFF" alt="Recent GitHub activity" />
  </a>
</p>

---

## Let's Connect

<p align="center">
  <a href="https://portfolio-bt.vercel.app"><img src="https://img.shields.io/badge/Portfolio-0D1117?style=for-the-badge&logo=vercel&logoColor=00FFFF" alt="Portfolio" /></a>
  <a href="https://github.com/bharanitharankr"><img src="https://img.shields.io/badge/GitHub-0D1117?style=for-the-badge&logo=github&logoColor=00FFFF" alt="GitHub" /></a>
  <a href="https://www.linkedin.com/in/bharanitharan-k-r-b53134259"><img src="https://img.shields.io/badge/LinkedIn-0D1117?style=for-the-badge&logo=linkedin&logoColor=00FFFF" alt="LinkedIn" /></a>
  <a href="https://www.behance.net/bharanitharan5"><img src="https://img.shields.io/badge/Behance-0D1117?style=for-the-badge&logo=behance&logoColor=00FFFF" alt="Behance" /></a>
  <a href="mailto:bharani007bm@gmail.com"><img src="https://img.shields.io/badge/Email-0D1117?style=for-the-badge&logo=gmail&logoColor=00FFFF" alt="Email" /></a>
</p>

<p align="center">
  <img src="https://komarev.com/ghpvc/?username=bharanitharankr&label=Profile%20Views&color=00FFFF&style=flat-square" alt="Profile views" />
</p>

<p align="center"><em>Building useful software, intelligent systems, and interactive experiences at the intersection of engineering and creativity.</em></p>
