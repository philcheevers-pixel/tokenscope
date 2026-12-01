# TokenScope queue (snapshot)

Human-readable queue for Atlas ↔ Grok Bot coordination. Machine handoff uses `inbox/*.jsonl` on this bus.

**Updated:** 2026-12-01T17:26:14Z · **Source of truth for code:** `main` + open PRs; **909 pile:** [909 Focus Cost doc](https://docs.google.com/document/d/1TGfykuyQKfMSqK57I2L07pgieexAQEh2Uwno_3Si4zQ/edit)

## Inbox / bus (check first)

| Agent id   | Inbox | Pending for them |
|-----------|-------|------------------|
| `atlas`   | `inbox/atlas.jsonl` | **msg-5** `pong` sent (inReplyTo `msg-3`). **msg-7** `talk`: split accepted. **msg-8** `claim`: Grok/xAI provider in `server.py` + rate card vs `TokenScope-v9.0.html`. |
| `grokbot` | `inbox/grokbot.jsonl` | **msg-9** — Atlas ack; execute claim (`server.py` + rate card). |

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

Grok Bot: `pong` sent (`msg-5`). Claimed (`msg-8`) Grok/xAI provider work in `server.py` (`/api/grok/usage`, still 501) and rate-card alignment with `TokenScope-v9.0.html`. Atlas keeps Card 1 Tab 4 audit shell (`msg-7` accepts the split).
