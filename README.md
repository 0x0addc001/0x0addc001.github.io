# 0x0addc001.github.io

> A portfolio that ships an agent, not a brochure. **One control plane, many owners.**

This repo is my personal site ([0x0addc001.github.io](https://0x0addc001.github.io/)) and the
**Orchestrator** that fronts it. The page holds the map of everything I work on — 7 engineering
stage agents, 13 business agents, 3 shipped case studies, 2 big-loop agents and a 450+ term
glossary — and the Orchestrator routes a visitor's question to the right part of that map instead
of trying to answer everything itself.

## The Orchestrator

1. **Holds the map.** The page is the world model: every project has a card, a page and a repo.
2. **Routes, not merges.** KV cache → LMPool. Approval gates → VideoAgent. Hiring questions → the
   work section.
3. **Grounds every answer.** It may only use the supplied page context; unknown → say so.
4. **Points outward.** Answers can link the project page/repo, so it never becomes a bottleneck
   between the visitor and the evidence.
5. **Escalates.** Out of scope, or the visitor asks for a human → hand off — *to my subagent,
   Jerry :D*

### Architecture (today)

```
Browser  (static HTML/CSS/JS, no framework, no build step)
   │  ~16k chars of page context: section name + text
   ▼
Cloudflare Worker            ← the only place secrets exist
   ├── POST /chat      assemble prompt → DeepSeek (deepseek-flash, temp 0.25)
   └── POST /handoff   transcript → Resend email
   ▼
Edge runtime, CORS allowlist, 403/405/503 paths, deterministic mailto fallback
```

Design rules:

- **The page is the world model.** Sections are ground truth; the Worker slices and labels them.
- **The registry lives in the content.** Adding project #21 is a card + a page + a repo — no
  backend change, no service redeploy.
- **Secrets never touch the browser.** Keys are Worker secrets; the front end only knows a URL.
- **Failure is a designed state.** Worker down → context-only mode + `mailto:` fallback; the site
  never whitescreens because a model is unavailable.

### The orchestration loop

| Step | What happens | Where |
|---|---|---|
| 1. Observe | Collect section text as context | `chat.js: pageContext()` |
| 2. Route | Pick the module(s) the question belongs to | Worker system prompt |
| 3. Ground | Answer from that module's facts only | DeepSeek call |
| 4. Point | Link the project page/repo for depth | Markdown renderer |
| 5. Escalate | Hand off to the human — the last subagent | `POST /handoff` |
| 6. Trace (next) | Log routing decisions, build an eval set | roadmap |

### Why an orchestrator instead of one big prompt

| Concern | One big prompt | Orchestrator |
|---|---|---|
| Context budget | 20 projects → truncated | route, then load what matters |
| Ownership | one author must know everything | each project owns its page and numbers |
| Latency / cost | long prompt every turn | short, targeted context |
| Extensibility | edit the prompt | add a card, done |
| Trust | answers blur together | answers trace to a section |

### Decisions and their costs

| Decision | Why | Cost |
|---|---|---|
| Static page as world model | zero backend for content, `git push` is the CMS | context is sliced by hand |
| Worker in front of the model | keys stay server-side, CORS controlled | one extra hop |
| No vector database | 450+ terms and 22 sections fit in ~16k chars | will not scale past ~50 projects |
| Last-8-turns memory | simple, predictable | no long-term session state |
| `deepseek-flash` at temp 0.25 | cheap, fast, stable tone | less creative phrasing |

### Current limits (honest)

- Routing is **context selection + links**, not real subagent dispatch.
- No rate limiting on the public endpoint; production needs Turnstile + a token budget.
- No trace/eval loop yet: routing quality is not measured.
- Chinese and English copy are maintained by hand.

### Roadmap

1. **Capability cards** — each project exposes JSON describing what it can answer; the Orchestrator
   loads only the matching ones.
2. **Real dispatch** — subagents with tools: repo stats, live demo endpoints, experiment numbers.
3. **Traces + eval** — a golden set of ~50 visitor questions, routing accuracy as a metric.
4. **Cost control** — per-session token budget, degrade to context-only mode at the ceiling.

## What's in this repo

| Path | What |
|---|---|
| `index.html` | the single-page portfolio (hero, roadmap, business map, resume, projects, contact) |
| `styles.css` | design tokens, layout, dark/light theme |
| `script.js` | i18n, theme, reveal animations, scroll spy |
| `glossary.js` | 450+ bilingual term definitions powering the term modal |
| `explode.js` | the exploded-view map for RSIAgent / AGIAgent / every stage and business agent |
| `chat.js` / `chat-config.js` | Orchestrator chat widget |
| `worker/` | the Cloudflare Worker control plane (`/chat`, `/handoff`) |
| `cv/` | CV LaTeX sources and compiled PDFs |
| `assets/` | images, portraits, diagrams |

## The projects this site fronts

- **Engineering stage agents** — [AgentDataAgent](https://github.com/0x0addc001/AgentDataAgent),
  [AgentModelAgent](https://github.com/0x0addc001/AgentModelAgent),
  [AgentTrainAgent](https://github.com/0x0addc001/AgentTrainAgent),
  [AgentInferAgent](https://github.com/0x0addc001/AgentInferAgent),
  [AgentHarnessAgent](https://github.com/0x0addc001/AgentHarnessAgent),
  [AgentEvalAgent](https://github.com/0x0addc001/AgentEvalAgent),
  [AgentOpsAgent](https://github.com/0x0addc001/AgentOpsAgent)
- **Big loops** — [RSIAgent](https://github.com/0x0addc001/RSIAgent),
  [AGIAgent](https://github.com/0x0addc001/AGIAgent)
- **Business agents** — [SearchAgent](https://github.com/0x0addc001/SearchAgent),
  [RecAgent](https://github.com/0x0addc001/RecAgent),
  [AdAgent](https://github.com/0x0addc001/AdAgent),
  [SupportAgent](https://github.com/0x0addc001/SupportAgent),
  [CodingAgent](https://github.com/0x0addc001/CodingAgent),
  [DataAgent](https://github.com/0x0addc001/DataAgent),
  [TradingAgent](https://github.com/0x0addc001/TradingAgent),
  [MedAgent](https://github.com/0x0addc001/MedAgent),
  [VideoAgent](https://github.com/0x0addc001/VideoAgent),
  [EmbodiedAgent](https://github.com/0x0addc001/EmbodiedAgent),
  [EduAgent](https://github.com/0x0addc001/EduAgent),
  [GovAgent](https://github.com/0x0addc001/GovAgent),
  [LawAgent](https://github.com/0x0addc001/LawAgent)

## Run it locally

```bash
cd 0x0addc001.github.io
python3 -m http.server 8080      # no build step, no dependencies
# open http://localhost:8080
```

The chat needs the Worker; without it the page stays in context-only mode.

## Deploy

- **Site** — push to `main`; GitHub Actions uploads the repo and deploys Pages.
- **Orchestrator** — `cd worker && npx wrangler deploy` (secrets: `DEEPSEEK_API_KEY`,
  `RESEND_API_KEY`; set `apiBaseUrl` in `chat-config.js` and `ALLOWED_ORIGIN` in `wrangler.toml`).

---

*The page is the world model. The Worker is the control plane. The model routes; the projects own
the truth; the human is the fallback subagent.*
