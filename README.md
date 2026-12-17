# Autonomous AI Email Assistant

A resilient, fail-closed Python IMAP/SMTP email triage and auto-reply daemon powered by Google Gemini (`gemini-2.5-flash`) and Pydantic structured outputs. Built with strict RFC-3834 loop prevention, non-destructive `BODY.PEEK[]` inbox inspection, XML boundary sanitization against indirect prompt injection, and hard programmatic guards on financial, legal, and credential-sensitive messages.

---

## System Flow

```text
Gmail INBOX (IMAP4_SSL :993)
  -> Query UNSEEN + UNFLAGGED UIDs (newest first, batch size 10)
  -> Fetch raw RFC822 bytes via BODY.PEEK[] (preserves UNSEEN state)
  -> MIME Parser & Heuristic Pre-Filter (email_parser.py)
       - Skips binary parts and Content-Disposition attachments
       - Strips HTML scripts/styles and quoted reply chains; caps body at 4,000 chars
       - Bypasses LLM for RFC 2369 lists, Precedence: bulk/list/junk, Auto-Submitted, noreply@
  -> Structured Gemini Triage Engine (ai_engine.py)
       - Neutralizes XML container tags; wraps untrusted mail in <email_data>
       - Enforces Pydantic EmailAnalysisResult JSON schema (temperature 0.1)
       - Retries transient 429/503 errors (4s / 12s / 25s); fails closed to manual review
  -> Guarded SMTP Dispatch & Inbox State Sync (smtp_sender.py + main.py)
       - Checks AUTO_REPLY_ENABLED killswitch, self-loop, bot patterns, Message-ID cache, 120s burst cooldown
       - Sends SSL :465 threaded reply with In-Reply-To, References, Auto-Submitted: auto-replied
       - Stars URGENT/ACTION_REQUIRED mail; leaves UNREAD if no auto-reply was sent
```

---

## Core Systems & Safety Engineering

- **Non-Destructive IMAP Polling (`imap_client.py`):** Queries `UNSEEN UNFLAGGED` messages so starred emails awaiting human review are never reprocessed, and reads payloads with `BODY.PEEK[]` so messages are not prematurely marked `\Seen` if downstream processing fails.
- **Attachment-Safe MIME Parsing & Zero-LLM Pre-Filtering (`email_parser.py`):** Ignores binary/attachment payloads (`Content-Disposition: attachment`), prefers `text/plain` over cleaned HTML, strips quoted reply history, and short-circuits mailing lists (`List-Unsubscribe`, `List-Id`), bulk mail (`Precedence`), and machine-generated mail (`Auto-Submitted`) before spending an LLM call.
- **Prompt Injection Defense & Forbidden-Zone Guardrails (`ai_engine.py`):** Neutralizes embedded XML tag escape attempts (`<email_body>`, `<email_data>`, etc.), forbids auto-replies on bank transfers, invoices, crypto, passwords, OTPs, legal contracts, or binding calendar commitments, and enforces a programmatic post-validation override that clears `suggested_reply` whenever `is_auto_reply_safe` is `False`.
- **Fail-Closed Fallbacks:** If Gemini returns blocked safety candidates, invalid JSON, non-retriable HTTP `4xx`, or exhausts retries, the engine returns `ACTION_REQUIRED` + `HIGH` priority + `is_auto_reply_safe: false` so critical messages are never dropped or auto-replied blindly.
- **RFC-3834 Loop-Safe SMTP Dispatch (`smtp_sender.py`):** Dispatches over TLS/SSL port `465` with sanitized `Subject` headers (preventing CRLF header injection), proper `In-Reply-To` / `References` threading, `Auto-Submitted: auto-replied`, a persistent `.reply_cooldown_cache.json` tracking the last `1,000` replied `Message-ID`s, and a `120`-second per-recipient micro-burst cooldown.

---

## Example Structured Triage Output

Every AI-analyzed email is validated against `EmailAnalysisResult` (`ai_engine.py`):

```json
{
  "category": "ACTION_REQUIRED",
  "priority": "HIGH",
  "summary": "Client requested confirmation of the updated Q4 invoice payment details and wire instructions.",
  "is_auto_reply_safe": false,
  "suggested_reply": null
}
```

Example routine inquiry where an acknowledgment draft is permitted:

```json
{
  "category": "ACTION_REQUIRED",
  "priority": "MEDIUM",
  "summary": "A colleague asked whether the API integration notes will be shared later today.",
  "is_auto_reply_safe": true,
  "suggested_reply": "Thank you for reaching out. I have received your message regarding the API integration notes and will follow up with the full update shortly."
}
```

---

## Project Structure

```text
Ai-email-assistant/
├── main.py              # Continuous daemon worker, batch loop, IMAP state sync, audit metrics
├── imap_client.py       # Context-managed IMAP4_SSL client using BODY.PEEK[]
├── email_parser.py      # Attachment-safe MIME parser, HTML cleaner, RFC heuristic pre-filter
├── ai_engine.py         # Gemini 2.5 Flash structured triage, XML sanitization, fail-closed fallbacks
├── smtp_sender.py       # RFC-3834/5322 SSL SMTP dispatcher with Message-ID & burst cooldown cache
├── config.py            # Typed environment configuration and port validation
├── requirements.txt     # Pinned Python dependencies
├── .env.example         # Environment variable template
├── LICENSE              # MIT License
└── README.md
```

---

## Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/Sibghat-Ullah016/Ai-email-assistant.git
cd Ai-email-assistant
```

### 2. Create a virtual environment and install dependencies

```powershell
# Windows (PowerShell)
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

```bash
# Linux / macOS
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure `.env`

Copy `.env.example` to `.env` and populate your credentials (use a **Gmail App Password**, not your account password):

```bash
cp .env.example .env
```

```env
# Gmail IMAP & SMTP Configuration
GMAIL_USER=your_email@gmail.com
GMAIL_APP_PASSWORD=your_16_character_app_password
IMAP_SERVER=imap.gmail.com
IMAP_PORT=993
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=465

# Google Gemini API
GEMINI_API_KEY=your_gemini_api_key_here

# Master Safety Switch (set to false for triage-only dry-run mode)
AUTO_REPLY_ENABLED=true
```

### 4. Run the daemon

```bash
python main.py
```

Press `Ctrl+C` to trigger a graceful shutdown and print the session `EXECUTION AUDIT SUMMARY`.

---

## Operational Constraints & Limitations

- **Recommended First Run:** Set `AUTO_REPLY_ENABLED=false` initially to observe triage classifications and IMAP starring behavior without sending outbound replies.
- **Polling Architecture:** Runs as a continuous foreground polling worker (`60s` idle interval, `10` emails/batch, `1.5s` throttle between LLM calls) rather than IMAP IDLE push notifications.
- **Gmail-Targeted Defaults:** While `IMAP_SERVER`/`IMAP_PORT` are read from `.env`, `GmailSMTPSender` currently targets `smtp.gmail.com:465` directly via class constants.
- **Local JSON Cache:** `.reply_cooldown_cache.json` stores recent `Message-ID`s and `120s` per-recipient burst timestamps locally (single-instance state, not shared across distributed workers).
- **Test Coverage:** Runtime guards and schema validation are enforced in code, but an automated `pytest` unit test suite is not yet included.

---

## License

This project is licensed under the [MIT License](LICENSE).
