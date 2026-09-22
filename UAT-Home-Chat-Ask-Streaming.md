# UAT / Smoke — Home chat on Ask plumbing with streaming

> Companion to [#60](https://github.com/bugscoderlab/open-notebook/issues/60) (spec), map [#56](https://github.com/bugscoderlab/open-notebook/issues/56), [ADR-019](https://github.com/bugscoderlab/open-notebook/blob/main/docs/7-DEVELOPMENT/decisions/ADR-019-home-chat-ask-delegation-streaming.md). Branch under test: **`feature/home-chat-ask-streaming`**.
>
> What changed, in one paragraph: home chat (web home-page widget **and** WhatsApp/Telegram bot asks) now runs the Ask pipeline wholesale and streams answers progressively — live text on web, paced short messages on messengers. Clarifying questions replace wrong guesses. Failures are always visible, never silent.

---

## Step 0 — Prereqs (do not skip)

- [ ] Branch `feature/home-chat-ask-streaming` checked out in `~/Documents/open-notebook-old`
- [ ] Dev stack running (Herdr dev tab): SurrealDB :8000 → API :5055 → worker → frontend :3000 → gateway
- [ ] **Gateway restarted after checkout** — `tsx` is non-watch; verify with `pgrep -fl "tsx src/index"` and check the pane shows `whatsapp adapter connected` (don't trust `herdr pane run` output into a busy pane; see the runbook's gotcha)
- [ ] **OpenRouter has credits** — the happy path needs them; without credits a question gets a *typed* `Insufficient credits` error (that error path is itself part of this UAT)
- [ ] API came up after the branch switch (uvicorn `--reload` handles it; confirm `API initialization completed` in the API pane)

## Step 1 — Web home chat (5 min)

- [ ] Open http://localhost:3000 → Home → type a real question about your notebooks (e.g. *"In one short paragraph: what is Open Notebook?"*)
- [ ] **Streaming**: the answer appears progressively, word by word — not one 30–90s wait followed by a wall of text
- [ ] Follow up with *"and what about pricing?"* → the bot remembers the previous turn (server-side memory works)
- [ ] Suggested follow-ups appear under the answer
- [ ] **Clarify gate**: ask something under-specified (e.g. *"how much?"*) → the bot replies with numbered clarifying questions instead of guessing (no search spin)
- [ ] Reload the page → open the same session from the sessions list → history (Q + A + suggestions) intact
- [ ] **New conversation** resets memory

**Record:** TTFB felt like ___ s; did the clarify question appear for ambiguous asks?

## Step 2 — WhatsApp (10 min)

Prereq: the dev gateway is paired (Settings → Chat integrations shows pairing done). The bot is the paired "Bugscoder" number; chat with it from your primary WhatsApp.

- [ ] Ask the same question as Step 1 → answer arrives as **several short messages in sequence**, ~1 second apart, not one giant message
- [ ] **First chunk quotes your question** (reply reference); later chunks don't
- [ ] No *"Still working…"* interim text — typing indicator only
- [ ] A trailing *"You could also ask:"* suggestions message arrives after the answer
- [ ] Ask a follow-up referencing the previous answer → conversational memory holds
- [ ] Long-answer check: ask for something big (*"list everything about X"*) → chunks stay readable (each ≤ ~1,200 chars), still paced ~1/sec
- [ ] `/search <query>` → instant numbered top-5 (commands stay non-streamed)
- [ ] `/new` → "New conversation started." → follow-up no longer remembers previous context
- [ ] `/help` → command list
- [ ] **Failure visibility**: with credits exhausted a question gets a plain-language error reply — never silence. (Already proven live on the branch; re-check after topping up that the happy path replaces it.)

**Record:** chunk sizes/speed felt natural? any out-of-order messages?

## Step 3 — Telegram (5 min, only if a bot token is set)

`OPEN_NOTEBOOK_TELEGRAM_BOT_TOKEN` is unset on the dev box today — skip unless configured. Same expectations as WhatsApp via the shared handler; Telegram replies additionally quote via reply_parameters.

## Step 4 — Regression sweep (5 min)

- [ ] Settings → Chat integrations: existing WhatsApp link still shows connected; Connect dialog shows the "connected" state (pairing UI untouched by this branch)
- [ ] **Ask tab (beta)**: unchanged — strategy/search/final progress + per-request clarify toggle still work (the branch consumes the Ask graph, it doesn't modify it)
- [ ] Main notebook chat: unaffected
- [ ] `/unlink` from WhatsApp unlinks; re-linking via `/start <code>` works

## Expected non-issues (known/accepted)

- **Time-to-FIRST-byte on messengers is unchanged** (~30–90s for a real question) — streaming changed *delivery*, not pipeline latency. The first *chunk* still waits for the strategy+search+synthesis stages. (The slim low-latency redesign was rejected; see ADR-019.)
- The gateway logs occasional Baileys `unexpected error in 'init queries'` ~60s after connect — harmless noise, session stays up.
- Backend `mypy` reports 7 pre-existing errors in `tests/test_integrations_api.py` — baseline, not from this branch.

## If something fails

1. Check the **API pane** for the turn's audit line (`endpoint=message.stream` / `endpoint=message`) and any stack trace
2. Check the **gateway pane** for `whatsapp: handler error` / `pairing status push failed`
3. Web client: browser console for SSE errors; network tab → `/api/home-chat/sessions/{id}/messages` stream events
4. File it against map #56 with the pane excerpts and the exact question text

## Sign-off

- [ ] All checked above pass → approve merge of `feature/home-chat-ask-streaming`; run `/code-review` on `main...feature/home-chat-ask-streaming` before merging
