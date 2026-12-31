# QuickVoice MCP: Your AI Assistant Gets a Phone Line

Remote MCP server (`https://api.quickvoice.app/mcp`) that lets **Claude, Gemini, ChatGPT, Meta Muse, Cursor, VS Code, Codex, and any MCP agent** place real-world phone calls and answer calls 24/7 with live human-in-the-loop safety.

**No Docker. No local server. No API keys.** Connect in 1 click over Streamable HTTP + OAuth 2.1.

- **Try free:** [quickvoice.app](https://www.quickvoice.app/?utm_source=github&utm_medium=organic&utm_campaign=quickvoice_mcp_readme) (`$0` / 14-day trial, 15 min US/CA, no card required)
- **Remote MCP URL:** `https://api.quickvoice.app/mcp`
- **Agent Instructions:** [quickvoice.app/instructions.md](https://www.quickvoice.app/instructions.md)

---

## 1-Click Connect

| Client | Install |
|---|---|
| **Claude & Claude Duet** *(all plans incl. Free)* | [Add QuickVoice Connector in 1 Click](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=QuickVoice&connectorUrl=https%3A%2F%2Fapi.quickvoice.app%2Fmcp) |
| **Cursor** | [Install in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=quickvoice&config=eyJ1cmwiOiJodHRwczovL2FwaS5xdWlja3ZvaWNlLmFwcC9tY3AifQ==) |
| **VS Code** | [Install in VS Code](vscode:mcp/install?name=quickvoice&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.quickvoice.app%2Fmcp%22%7D) |
| **Gemini & Gemini Agents** | Open [gemini.google.com/customize/connectors](https://gemini.google.com/customize/connectors) → add `https://api.quickvoice.app/mcp` (OAuth) → invoke `@QuickVoice` |
| **ChatGPT & ChatGPT Dots** | Open `chatgpt.com/plugins` → **Add custom MCP server** → `https://api.quickvoice.app/mcp` (OAuth 2.1) |
| **Meta Muse** | Ask Muse to add a Custom Connector (`streamable HTTP`, `https://api.quickvoice.app/mcp`, OAuth) |

### 1-Command CLI Clients
```bash
# Claude Code
claude mcp add --transport http quickvoice https://api.quickvoice.app/mcp

# Codex
codex mcp add quickvoice --url https://api.quickvoice.app/mcp && codex mcp login quickvoice

# OpenClaw
openclaw mcp add quickvoice --url https://api.quickvoice.app/mcp --transport streamable-http && openclaw mcp login quickvoice

# Hermes Agent
hermes mcp add quickvoice --url https://api.quickvoice.app/mcp --auth oauth
```

---

## Try These Prompts Right After Connecting

- *"Call my dentist and ask for the earliest Tuesday morning cleaning."*
- *"Call this Tokyo restaurant in polite Japanese and book 2 seats at 7:30pm."*
- *"Call airline support, navigate the phone tree, wait on hold, and warm-bridge me onto the live call when a human picks up."*

---

## What It Handles

- **Real outbound calls + 24/7 inbound answering** on one line.
- **18 native languages & 28 countries live** (+16 EU/EEA soon): ask in English, call in local Japanese/Korean/Spanish/French/German/Mandarin/etc., get your summary back in English.
- **IVR menus & 2-hour hold queues:** presses keypad digits (`press_dtmf`) and waits quietly on hold without dropping early.
- **Two-way MCP tool use mid-call:** books directly into Cal.com / Calendly and updates CRM, Slack, or Notion while on the call.
- **Live Human-in-the-Loop (HITL) controls:**
  - Preview and confirm before every call
  - Credit cards & SSNs blocked from AI prompts
  - **Warm phone bridge:** dials you into the live call for card/deposit or voice authorization, pauses recording, and steps off
  - **Mid-call whisper & 1-tap kill switch** from chat or [beta.quickvoice.app](https://beta.quickvoice.app)

## Pricing

- **Free Trial:** `$0` / 14 days, no card, 15 min on shared US/CA test line
- **Pay-As-You-Go Outbound:** `$4.99` / 30 min or `$14.99` / 100 min (no subscription; unlocks 28 countries, 2-hour holds, outbound recordings)
- **Dedicated US Line:** `$9.99/mo` or `$99/yr` (50 rollover min/mo, 24/7 inbound answering + booking)
- **Unanswered or busy outbound calls:** Always `$0` (never billed)

*(International calls use `2x` / `3x` minute multipliers by country. See [quickvoice.app/pricing](https://www.quickvoice.app/pricing?utm_source=github&utm_medium=organic&utm_campaign=quickvoice_mcp_readme).)*

---

## Links & Guides

- [QuickVoice Homepage](https://www.quickvoice.app/?utm_source=github&utm_medium=organic&utm_campaign=quickvoice_mcp_readme)
- [Give Claude a Phone Line](https://www.quickvoice.app/claude-phone-line)
- [Give Gemini a Phone Line](https://www.quickvoice.app/gemini-phone-line)
- [Give ChatGPT a Phone Line](https://www.quickvoice.app/chatgpt-phone-line)
- [Give Meta Muse a Phone Line](https://www.quickvoice.app/muse-phone-line)
- [International AI Calling Directory (28 Countries)](https://www.quickvoice.app/international-calling)
- [Full LLM Reference (`llms-full.txt`)](https://www.quickvoice.app/llms-full.txt)

<details>
<summary>Legacy v0 local / Docker stdio wrapper (deprecated)</summary>

Earlier versions of this repository wrapped an older API-key stdio bridge via Docker. That setup is deprecated. Use the 1-click remote MCP server at `https://api.quickvoice.app/mcp` above (OAuth 2.1, zero API keys, zero local container).

</details>
