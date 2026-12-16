<p align="center">
  <img src="icon.png" alt="API Scavenger Icon" width="96" />
</p>

<h1 align="center">API Scavenger</h1>

<p align="center">
  <strong>Your AI. Your providers. Your rules.</strong><br/>
  A native, local-first Android personal AI agent, multi-provider free-tier router, and portable local Wi-Fi <code>/v1</code> gateway — zero subscriptions, zero backend servers, 100% on-device.
</p>

<p align="center">
  <a href="https://arkonix-ai.github.io/api-scavenger-public/">Website</a> ·
  <a href="https://github.com/Arkonix-AI/api-scavenger-public/releases">Download Signed APK</a> ·
  <a href="https://arkonix-ai.github.io/api-scavenger-public/privacy.html">Privacy Policy</a> ·
  <a href="https://github.com/Arkonix-AI/api-scavenger-public/issues">Issues</a> ·
  <a href="catalog.json">Live Model Catalog</a>
</p>

---

## What's New (`v1.0.0`)

- **P0 Privacy, Taint & LAN Security Hardening:** Enforced `minDataPolicy` privacy floors across threads and auxiliary routes, cross-turn external taint approval gating, SSRF/DNS-rebinding guards, LAN proxy `Origin` validation, masked token snippets, and strict OpenAI/Anthropic HTTP error handling.
- **Responsive Off-Main-Thread Startup:** Moved heavy container, Android Keystore AES-GCM vault, and SQLite initialization off the main thread behind a splash gate.
- **Smarter Router Failover & Escalating Cooldowns:** Added 5xx escalating cooldown backoffs, automatic reliability demotion, blank-stream failover guards, and consistent subagent routing modes.
- **Reliable Multi-Step Tool Synthesis & Keyless News RSS:** Raised the tool loop budget (`6` rounds) with automatic last-round synthesis recovery, collapsible agent step summary cards, and keyless Google News RSS feeds alongside DuckDuckGo, Wikipedia, and GitHub search.
- **`agentskills.io` Parity & Skill Security Gating:** Full frontmatter support, Tier 2 reference files, `SkillAuditor` quarantine gating (`PENDING_APPROVAL`), and draft validation.
- **UI, Accessibility & Release Hardening:** Polished Compose layout behavior across portrait, landscape, and soft keyboard states, added semantic `Role.Switch` accessibility toggles, refined `Unsalad` cleanup, and verified R8 shrinking across 343 automated tests.

---

## Core Features

### Free-First Multi-Provider Meta-Router
- Pool free API keys across **Groq**, **Google AI Studio (Gemini)**, **NVIDIA NIM**, **GitHub Models**, **OpenRouter `:free`**, **Pollinations AI**, **OVHcloud**, **Cerebras**, **Mistral**, or local **Ollama / LM Studio** — plus zero-key **LLM7.io** out of the box.
- **Multi-key pooling** per provider (`K1 → K2 → K3`) with a **Hard Wallet Guard** so paid keys are never touched while free or self-hosted routes are available (unless pinned in `MANUAL` mode).
- **Bomb-proof failover & persisted telemetry:** Provider-interleaved failover, key-level `401/403` isolation, 24h `404` dead-model hiding, empty `HTTP 200` stream recovery, persisted EWMA speed telemetry (`ms`, `tok/s`), and 1-tap parallel Benchmark.

### Portable Local Wi-Fi `/v1` Gateway (Optional)
- Turn your Android phone into a pocket multi-provider AI router on your local Wi-Fi.
- Exposes OpenAI (`POST /v1/chat/completions`, `GET /v1/models`) and Anthropic (`POST /v1/messages`) endpoints with tool-call parity, protected by an auto-generated `scav_...` Bearer / `x-api-key` token.
- Connect laptop tools like **Cursor**, **Cline**, **Aider**, **Claude Code**, or any OpenAI/Anthropic SDK (`OPENAI_BASE_URL=http://<phone-ip>:8787/v1` or `ANTHROPIC_BASE_URL=http://<phone-ip>:8787`).

### Two-Tier Local Memory Vault
- **Tier 1 Core Profile** (editable) + **Tier 2 Episodic Vault** (day-grouped, SQLite FTS full-text searchable) accessible from normal chat via `memory_search`, `memory_save`, and `session_search`.
- 1-tap Markdown export (`memories.md`) or full wipe anytime.
- **Memory Guard:** Personal memory is automatically stripped before sending to public or free-training providers — even mid-failover.

### Modular `SKILL.md` Packs & Slash Commands
- Create, inspect, refine, toggle, or roll back Markdown skills directly in chat with automatic versioning and `agentskills.io` compatibility.
- Built-in commands: `/council` (parallel multi-model reasoning), `/deep-research`, `/learn`, `/customize`, `/ration`, plus routing modes `/auto`, `/think`, `/fast`, and `/manual`.

### Token Economy, Web Grounding & Mobile UX
- **Ration Mode & 1-Tap Compress:** Slash token burn on demand and fold long chats into compact Rolling Capsules while preserving daily budgets across hour rollovers.
- **Unsalad (`✨ Fix`):** 0ms on-device typo cleanup with optional AI polish and 1-tap `UNDO`.
- **Live Web Grounding:** Prefers native Google Search Grounding when a Gemini key is configured, with a multi-backend fallback chain (Tavily, self-hosted SearXNG, Exa, Serper, DuckDuckGo) and tappable source chips.
- **Live AI Theming:** Ask the AI to restyle the app's theme, accent colors, and ambient effects (Cyber Rain, Snow, Embers, Starfield) — guarded by automatic WCAG ≥4.5:1 contrast checks and offline 1-tap Reset.

---

## Privacy & Security

- **Zero Backend Servers:** Direct, user-controlled connections from your phone to the AI providers you configure. Zero developer servers, zero accounts, zero analytics.
- **Hardware-Backed Key Vault:** API keys are encrypted on-device with Android Keystore AES-GCM and `android:allowBackup="false"`.
- **Cross-Turn Prompt-Injection Taint Guard:** When external web/URL/MCP content enters a turn, side-effect tools pause for 1-tap *Allow Once / Deny* approval, and background memory/skill learning is suppressed.
- **Auto-Heal Permission Containment:** Background skill updates and Auto-Heal can never silently widen tool or MCP permissions without manual approval.

---

## Quick Start

1. Download the latest signed APK from [GitHub Releases](https://github.com/Arkonix-AI/api-scavenger-public/releases) (Android 8.0+ / `minSdk 26`).
2. Chat immediately via zero-key **LLM7.io**, or open **Key Vault** to add free keys from **Groq**, **Google AI Studio**, **GitHub Models**, **NVIDIA NIM**, **OpenRouter**, or **Pollinations AI**.
3. Type `/` in the chat bar to browse routing modes and Skill Packs.
4. *(Optional)* Open **Drawer → LAN `/v1` Proxy** to share your phone's router over local Wi-Fi.
