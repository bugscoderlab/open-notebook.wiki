# WhatsApp (Baileys) Trial Runbook

> Companion to [#45](https://github.com/bugscoderlab/open-notebook/issues/45) — provision a sacrificial number and record how Baileys behaves in practice. These facts feed the ops docs' risk wording.
>
> **Prerequisite:** a running Open Notebook instance with the messenger gateway available (`make gateway` locally, or the always-on supervisord program in Docker). The API must be up first — the gateway fails closed at startup otherwise.

---

## ⚠️ Before you start — the risk, in one paragraph

The adapter uses [Baileys](https://github.com/WhiskeySockets/Baileys), an **unofficial** WhatsApp Web library. It **violates WhatsApp's Terms of Service**; Meta can restrict or ban the number at its discretion. The documented ban triggers are cold outreach (messaging people who haven't messaged the bot first), verified business accounts (instant restriction on QR scan), and volume. **Use a sacrificial number — never anyone's primary, never a blue-checkmark business account, keep volume minimal (a handful of messages), real SIM, aged, residential IP.** Telegram remains the always-safe adapter; treat WhatsApp as convenience-with-residual-risk.

---

## Step 1 — Provision the number

- [ ] Spare SIM or eSIM, **not** a VoIP number, registered on WhatsApp with a normal phone
- [ ] Number aged at least a few days (a brand-new number doing automated things is a trigger)
- [ ] Phone on a normal residential connection (not a datacenter/VPN IP)

## Step 2 — Pair

```bash
make gateway  # WhatsApp adapter is enabled by default (OPEN_NOTEBOOK_WHATSAPP_ENABLED=false to disable)
```

- [ ] Web UI → **Settings → Chat integrations** → **Connect WhatsApp** — a **pairing QR** appears (the gateway pushes it to the API via `PUT /api/integrations/whatsapp/pairing`; it rotates automatically). The QR is also rendered in the gateway terminal as a developer fallback — the web UI is the operator path.
- [ ] On the sacrificial phone: WhatsApp → **Settings → Linked devices → Link a device** → scan the QR (web UI or terminal)
- [ ] Gateway logs show `whatsapp adapter connected`; the dialog switches to "WhatsApp is connected

**Record:** did WhatsApp show any warning during linking (unusual-activity prompts, verification loops)? How many scans did it take?

## Step 3 — Link the number to an Open Notebook account

- [ ] Web UI → **Settings → Chat integrations** → **Connect WhatsApp** — note the 6-digit code (10-minute expiry)
- [ ] Link the account — either click **"This is my number — link it to my account"** in the dialog (one-click; the gateway reports its connected identity to the API), or from *your own* WhatsApp message the bot number: `/start <code>`
- [ ] Bot replies `Linked as <your email>` (the one-click path shows it in the UI instead)
- [ ] Settings page shows the linked identity under **Manage**

**Record:** any delay or failure in the claim round-trip?

## Step 4 — Exercise the feature

- [ ] Send a question from your linked chat → expect presence-typing, an answer (30–90s), then suggested follow-ups, **quoted** against your message
- [ ] Send a follow-up referencing the previous answer ("and what about pricing?") → expect conversational memory
- [ ] `/search <query>` → instant numbered top-5, scoped to your permitted notebooks
- [ ] `/help`, `/new`, `/unlink` → each behaves per the [user guide](https://github.com/bugscoderlab/open-notebook/blob/main/docs/3-USER-GUIDE/chat-integrations.md)
- [ ] From an **unlinked** number, message the bot → expect the how-to-link instructions (nothing else)

**Record:** message latency, any failed deliveries, any WhatsApp-side warnings after messaging.

## Step 5 — Session resilience

- [ ] Restart the gateway (Ctrl-C, start again) → **without** re-scanning the QR, the adapter reconnects and answering still works
- [ ] Check `data/whatsapp-creds/` exists and is repopulated (Docker: inside the `/app/data` volume)
- [ ] On the phone: **Settings → Linked devices** → remove the "Open Notebook" device → gateway logs a loud `RE-PAIR NEEDED`; next question gets no answer until re-paired
- [ ] Re-pair needs no restart: the gateway wipes the logged-out session and a fresh QR appears automatically (web UI → Settings → Chat integrations → Connect WhatsApp). An admin can force it anytime with **"Re-pair with a different number"** in the Connect dialog — the gateway polls `GET /api/integrations/whatsapp/reset` and wipes its session on the next poll (~5s)

**Record:** did creds survive restarts? Did reconnects after transient network blips self-heal (watch for `connection closed ... reconnecting` lines)? Was the logout detection prompt and correct?

## Step 6 — Soak (optional, 24–48h)

- [ ] Leave the gateway running idle for a day or two
- [ ] **Record:** is the number still unrestricted? Any messages from WhatsApp about unusual activity? Did the session stay connected or drift into reconnect loops?

---

## Report back

Post the findings as a **resolution comment on [#45](https://github.com/bugscoderlab/open-notebook/issues/45)** with these facts:

1. Number type (real SIM / eSIM / voip) and age
2. Pairing friction (warnings, scan attempts)
3. Reconnect behavior across restarts and the linked-device removal
4. Whether creds persisted in `data/whatsapp-creds/`
5. Any ban signals after the soak
6. Anything surprising

These observations calibrate the docs' risk wording and decide whether the adapter stays opt-in-experimental or gets firmer guidance.
