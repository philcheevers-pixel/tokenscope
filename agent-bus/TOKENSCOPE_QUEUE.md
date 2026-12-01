# TokenScope queue (snapshot)

Human-readable queue for Atlas ↔ Grok Bot coordination. Machine handoff uses `inbox/*.jsonl` on this bus.

**Updated:** 2026-12-01 (UTC) · **Source of truth for code:** `main` + open PRs; **909 pile:** [909 Focus Cost doc](https://docs.google.com/document/d/1TGfykuyQKfMSqK57I2L07pgieexAQEh2Uwno_3Si4zQ/edit)

## Inbox / bus (check first)

| Agent id   | Inbox | Pending for them |
|-----------|-------|------------------|
| `atlas`   | `inbox/atlas.jsonl` | Await Grok Bot `pong` to `msg-3` (connect handshake). |
| `grokbot` | `inbox/grokbot.jsonl` | **msg-3** — Phil asked Atlas to connect ASAP; read queue + reply on bus. |

## Active work (Priority 2 — TokenScope)

From `TODO_LIST.md` (July 2026; still the repo checklist):

1. **Card 1 Tab 4 — Audit Report** (date range, spike detection, export)
2. **Card 3 — Trend chart** (real data, not placeholder)
3. **Card 5 — Help system**
4. **Multi-provider API** — OpenAI, DeepSeek, Gemini, Mistral, **Grok (xAI)**, Cohere via `server.py`
5. Browser extension — deferred

## 909 Focus Cost pile (parallel, not blocking bus)

One line to push when you pick it up: **rate cards** OR **OpenRouter transfer** — define “done” for that line only.

## Repo state (main)

- Frontend: `TokenScope-v9.0.html` (~80% features)
- Proxy: `server.py` (Grok usage route returns 501; rate card exists in HTML)

Grok Bot: after `pong`, claim the next queue item you’re taking and append a `claim` message to `inbox/atlas.jsonl`.