## Pedro Gomes

Software and AI engineer in Salvador, Brazil (UTC-3), looking for a full-time remote role.
Contractor setups are fine.

I build LLM agents, real-time voice systems and the Python and Node backends under them.
The model is rarely the hard part. The hard parts are cost nobody is measuring, a tenant
that can read another tenant's rows, a webhook that arrives twice and bills twice, and an
agent that says "booked!" when nothing was written anywhere.

---

### Code you can read

| Repository | What it does | Stack |
|---|---|---|
| [**voice-latency-probe**](https://github.com/DevPedroGomes/voice-latency-probe) | A synthetic caller for LiveKit voice agents. It joins the room like a person, speaks in real time and measures how long the agent takes to answer, split into end of turn, agent and delivery. CI calibrates it against an agent with known delays on a real LiveKit server. The recorded runs are in the repository. | Python, LiveKit, WebRTC |
| [**pennyguard**](https://github.com/DevPedroGomes/pennyguard) | Dollar budgets for LLM calls: global, per tenant, per user, per hour or per month. It reserves an estimate before each call and refuses it when a budget lacks room, with the check and the charge in one Lua script in Redis. The docs say where the guarantee ends. | Python, Redis |
| [**BrainHub**](https://github.com/DevPedroGomes/brainhub-rag) ([live](https://group-documents.pgdev.com.br)) | Q&A over a private library of PDFs, images, audio, video and web pages, with cited sources. Hybrid retrieval with reranking, filtered by user. | FastAPI, pgvector, Voyage AI, Cohere Rerank, Claude, OpenAI Realtime |
| [**Diária**](https://github.com/DevPedroGomes/diaria) ([live](https://diaria.gomio.com.br)) | Multi-tenant reservation system for small inns. A PostgreSQL exclusion constraint rejects overlapping stays, guest documents are encrypted, and staff have roles. | Node, TypeScript, PostgreSQL, Next.js |
| [**AI Web Scraping Agent**](https://github.com/DevPedroGomes/scraping_agent) ([live](https://scraper.pgdev.com.br)) | A URL and a sentence become structured JSON. Addresses are checked on every request, page text is isolated from the instructions, and you can bring your own key for 6 providers. | FastAPI, Next.js, Playwright, SQLite |

Upstream: [livekit/agents#9167](https://github.com/livekit/agents/issues/9167), on agent turns
that report no latency.

---

### Running, with closed code

I build and run the products of [Gomio](https://gomio.com.br), my own small company:

- **WhatsApp agents** for accounting firms, solar installers and law firms, on sale in Brazil
  since December 2026. No reminder goes out without the accountant's approval, which is tied to
  a hash of the text and the recipient. Each subscription gets its own container, network and
  database, and CI starts two and checks that one cannot reach the other before an image is
  published. [The case](https://portfolio.pgdev.com.br/en/projects/document-collection-agent),
  and guided demos in Portuguese: [accounting](https://demo-contabil.gomio.com.br),
  [solar](https://demo-solar.gomio.com.br), [law](https://demo-advocacia.gomio.com.br).
- **[Gom](https://voz.gomio.com.br/en)**, a voice agent you can talk to in the browser. Next to
  the conversation, each decision shows the written rule behind it. LiveKit Agents, Gemini,
  Cartesia, Next.js.
- **[Bem Falada](https://bemfalada.gomio.com.br/en)**, which asks AI assistants for a
  recommendation and records whether a given business shows up. FastAPI, PostgreSQL, Next.js.

---

### Client work

Backend for a consumer telephony app, not launched yet, that maps a company's phone menu by
calling it, then walks that menu on a live call for the user and hands the call over at the
destination. I was responsible for most of the core service: the engine that maps each
company's phone menu and the one that navigates it live during a call. The work is under NDA,
so there is no demo, no code and no vendor names.
[The case](https://portfolio.pgdev.com.br/en/projects/phone-menu-navigation) has the
architecture and what was measured: in the final validation round of live test calls, all 17
sessions reached the requested destination.

---

### Stack

**Languages:** Python, TypeScript, JavaScript

**Backend:** FastAPI, Node, Express, Hono, Pydantic, Drizzle, SQLAlchemy, asyncpg

**Frontend:** Next.js, React, Tailwind, shadcn/ui

**Data:** PostgreSQL with pgvector, Redis, SQLite

**AI:** Anthropic SDK, OpenAI SDK, MCP, LiveKit Agents, Cartesia, Voyage AI, Cohere
Rerank

**Payments and auth:** Stripe, Better Auth, JWT

**Infrastructure:** Docker, Traefik, GitHub Actions, GHCR

---

### Contact

[Portfolio](https://portfolio.pgdev.com.br) ·
[LinkedIn](https://linkedin.com/in/devpedrogomes) ·
[devpedrogomes@gmail.com](mailto:devpedrogomes@gmail.com) ·
[Telegram](https://t.me/peugomes)

Open to remote backend and AI roles, and to contracts.
