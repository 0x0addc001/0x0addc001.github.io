# Orchestrator

> The front door agent of this portfolio. **One control plane, many owners.**

Most portfolio sites are a brochure with a contact form. This one ships an agent that knows the
whole map and routes a visitor to the right part of it: 7 engineering stage agents, 13 business
agents, 3 shipped case studies, 2 big-loop agents, and a 450+ term glossary. The Orchestrator does
not try to answer everything itself — it decides *which project should answer*, grounds the reply in
that project's page, and hands off to the human when it cannot.

## What it is responsible for

1. **Holds the map.** The page is the world model: every project has a card, a page, and a repo.
2. **Routes, not merges.** A question about KV cache goes to LMPool; a question about approval gates
   goes to VideoAgent; a question about the interview goes to the work section.
3. **Grounds every answer.** It may only use the supplied page context. Unknown → say so.
4. **Points outward.** Every answer can link the project page/repo, so the Orchestrator never
   becomes a bottleneck between the visitor and the evidence.
5. **Escalates.** Out of scope, or the visitor asks for a human → handoff with the transcript.

## Architecture (today)

```
Browser  (static HTML/CSS/JS, no framework, no build step)
   │  ~16k chars of page context: section name + text
   ▼
Cloudflare Worker            ← the only place secrets exist
   ├── POST /chat      assemble prompt → DeepSeek (deepseek-flash, temp 0.25)
   └── POST /handoff   transcript → Resend email → Jialiang
   ▼
Edge runtime, CORS allowlist, 403/405/503 paths, deterministic fallback
```

Design rules behind it:

- **The page is the world model.** Sections are ground truth; the Worker slices and labels them
  (`intro`, `education`, `work`, `projects`, `use-cases`, `contact`).
- **The registry lives in the content.** Adding project #21 is a card + a page + a repo — no backend
  change, no redeploy of any service.
- **Secrets never touch the browser.** Keys are Worker secrets; the front end only knows a URL.
- **Failure is a designed state.** Worker down → context-only mode + `mailto:` fallback. The site
  never whitescreens because the model is unavailable.

## The orchestration loop

| Step | What happens | Where |
|---|---|---|
| 1. Observe | Collect section text as context | `chat.js: pageContext()` |
| 2. Route | Pick the module(s) the question belongs to | Worker system prompt |
| 3. Ground | Answer using that module's facts only | DeepSeek call |
| 4. Point | Link the project page/repo for depth | Markdown renderer |
| 5. Escalate | Hand off to the human — the last subagent | `POST /handoff` |
| 6. Trace (next) | Log routing decisions, build an eval set | roadmap |

## Why an orchestrator instead of one big prompt

| Concern | One big prompt | Orchestrator |
|---|---|---|
| Context budget | 20 projects → truncated | route, then load only what matters |
| Ownership | one author must know everything | each project owns its page and numbers |
| Latency / cost | long prompt every turn | short, targeted context |
| Extensibility | edit the prompt | add a card, done |
| Trust | answers blur together | answers are traceable to a section |

## Decisions and their costs

| Decision | Why | Cost |
|---|---|---|
| Static page as world model | zero backend for content, `git push` is the CMS | context must be sliced by hand |
| Worker in front of the model | keys stay server-side, CORS controlled | one extra network hop |
| No vector database | 450+ terms and 22 sections fit in ~16k chars | will not scale past ~50 projects |
| Last-8-turns memory | simple, predictable | no long-term session state |
| `deepseek-flash` at temp 0.25 | cheap, fast, stable tone | less creative phrasing |

## Current limits (honest)

- Routing today is **context selection + links**, not real subagent dispatch.
- No rate limiting on the public endpoint; production needs Turnstile + a token budget.
- No trace/eval loop yet: routing quality is not measured.
- The Chinese and English copy are maintained by hand.

## Roadmap

1. **Capability cards.** Each project exposes a small JSON describing what it can answer; the
   Orchestrator loads only the matching ones.
2. **Real dispatch.** Subagents with tools: repo stats, live demo endpoints, experiment numbers.
3. **Traces + eval.** A golden set of ~50 visitor questions, routing accuracy as a metric.
4. **Cost control.** Per-session token budget, degrade to context-only mode at the ceiling.

## Running it

```bash
cd worker
npx wrangler secret put DEEPSEEK_API_KEY
npx wrangler secret put RESEND_API_KEY
npx wrangler deploy
```

Then set `apiBaseUrl` in `chat-config.js` and `ALLOWED_ORIGIN` in `wrangler.toml`.

---

*The page is the world model. The Worker is the control plane. The model routes; the projects own
the truth; the human is the last subagent.*
