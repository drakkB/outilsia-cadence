# Cadence by OutilsIA

**Cadence** is a native Rust desktop & MCP control center that tracks your **AI subscriptions, API budgets, and live quotas across 6 AI CLIs** locally on Windows and Linux — with an optional **Zero-Outage Hybrid Bridge** to offload lightweight tasks or fail over on HTTP 429 to your local GPU, without cloud accounts or OAuth tokens read by default.

- **English landing page & downloads**: https://scorezenith.com/apps/cadence
- **French landing page & downloads**: https://outilsia.fr/telecharger-cadence
- **All OutilsIA apps**: https://outilsia.fr/telecharger

## What's New in `v0.5.0`

- **Native Bilingual UI (`EN | FR`) + OS Auto-Detection**: instant 1-click `FR | EN` toolbar toggle persisted in SQLite, automatically defaulting to your Windows/Linux OS locale on first launch — including a **bilingual printable A4 PDF Accounting Dossier** (Pro).
- **1-Click Detected AI Plans & Idle CLI Footprint**: inspects which paid tiers are already signed in across your 6 CLIs, flags CLIs idle for > 7 days, computes your annual run-rate with EUR and USD kept strictly separate (no guessed FX rates, no invented renewal dates), and imports them in 1 click.
- **Zero-Outage Hybrid Bridge (`cadence --bridge` on `127.0.0.1:11480`, opt-in)**: native OpenAI `/v1/chat/completions` and Anthropic `/v1/messages` local proxy that routes light tasks to Ollama/LM Studio/llama-server at $0 and automatically fails over on HTTP 429/529, with a zero-PII SQLite savings ledger (prompt bodies are never stored).
- **6 native read-only CLI collectors**: Codex (`app-server`, Windows -> WSL fallback), Claude Code (`2.1.x` `/usage`), Grok Build WSL, Gemini / Antigravity multi-profile (live Neon & Carbon quotas + 429 countdown), OpenCode (`*-free` models + 7-day stats), and Cursor (`agent status` & curated models).
- **8-tool local MCP server (`cadence --mcp-stdio`)**: `read_quotas`, `refresh_quotas`, `recommend_provider`, `read_priorities`, `read_spending_summary`, `read_bridge_savings`, `report_quota`, `read_reported_quotas`.
- **Local renewal & invoice import without mail OAuth**: drag-and-drop `.eml` receipts or bank `.csv` exports directly into Cadence, or use the bundled Chrome/Edge extension (`0.1.13`) on billing pages and Gmail/Outlook Web.
- **Transparent Free + Offline Pro model**: 100% of the core (6 CLI collectors, 8 MCP tools, manual Hybrid Bridge, `.md`/`.csv`/`.json`/`.ics` exports, bilingual UI, 1-click detected plans import) is free forever with no key; optional one-time **Cadence Pro** (`€19` personal / `€79` 5-seat team, verified 100% offline with Ed25519) unlocks the Printable A4 PDF Accounting Dossier, AI Subscription Overlap & Idle CLI Audit, and 1-Click Hybrid Bridge Routing Presets.

## Downloads (`0.5.0`)

- **Windows x64 (ZIP · 7.2 MB)**: https://outilsia.fr/download/cadence/0.5.0/windows
- **Windows x64 Portable (EXE · 17.3 MB)**: https://outilsia.fr/download/cadence/0.5.0/windows-portable
- **Linux x64 (tar.gz · 9.1 MB · glibc >= 2.39)**: https://outilsia.fr/download/cadence/0.5.0/linux
- **Chrome / Edge extension `0.1.13` (ZIP · 11.4 KB)**: https://outilsia.fr/download/cadence/0.5.0/extension
- **SHA-256 & manifest**: https://outilsia.fr/static/downloads/cadence/0.5.0/SHA256SUMS.txt

> Note: Windows executables are not Authenticode-signed yet; verify checksums against `SHA256SUMS.txt`.

---

Built in France by Chris Drakkeng — **OutilsIA** ([outilsia.fr](https://outilsia.fr)), the software brand of [ScoreZenith](https://scorezenith.com).
