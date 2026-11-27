# Cadence by OutilsIA

**Cadence** is a native Rust desktop & MCP control center that tracks your **AI subscriptions, API budgets, and live quotas across 6 AI CLIs** locally on Windows and Linux — without cloud accounts or OAuth tokens read by default.

Official download page & documentation: **https://outilsia.fr/telecharger-cadence** · All OutilsIA apps: **https://outilsia.fr/telecharger**

## Highlights (`v0.2.0`)

- **6 native read-only CLI collectors**: Codex (`app-server`, Windows → WSL fallback), Claude Code `2.1.x` (`/usage`), Grok Build WSL, Gemini / Antigravity multi-profile (live Neon & Carbon quotas + 429 countdown), OpenCode (`*-free` models + 7-day stats), and Cursor (`agent status` & curated models).
- **7-tool local MCP server (`cadence --mcp-stdio`)**: `read_quotas`, `refresh_quotas`, `recommend_provider`, `read_priorities`, `read_spending_summary`, `report_quota`, `read_reported_quotas`.
- **Local renewal & invoice import without mail OAuth**: drag-and-drop `.eml` receipts or bank `.csv` exports directly into Cadence, or use the bundled Chrome/Edge extension (`0.1.13`) on billing pages and Gmail/Outlook Web.
- **Separated EUR/USD accounting**: monthly Markdown (`.md`), French Excel CSV (`.csv`), calendar (`.ics`), and JSON exports.
- **Transparent model**: complete Free edition (0 €); optional one-time **Cadence Pro** license verified 100% offline with Ed25519 (no recurring subscription).

## Downloads (`0.2.0`)

- **Official page**: https://outilsia.fr/telecharger-cadence
- **Windows x64 (ZIP · 5.8 MB)**: https://outilsia.fr/download/cadence/0.2.0/windows
- **Linux x64 (tar.gz · 7.9 MB)**: https://outilsia.fr/download/cadence/0.2.0/linux
- **Chrome / Edge extension 0.1.13 (ZIP)**: https://outilsia.fr/download/cadence/0.2.0/extension
- **SHA-256 & manifest**: https://outilsia.fr/static/downloads/cadence/0.2.0/SHA256SUMS.txt

> Note: Windows executables are not Authenticode-signed yet; verify checksums against `SHA256SUMS.txt`.

---

Built in France by Chris Drakkeng — **OutilsIA** ([outilsia.fr](https://outilsia.fr)), the software brand of [ScoreZenith](https://scorezenith.com).
