# Projects — Mark Tsai

Local-first AI builder. I build tools, test them on real use, and iterate with multi-AI orchestration (Muse dispatching Claude Code, Gemini, Cloudflare Workers AI).

| Project | What | Stack | Status |
|---|---|---|---|
| [Livestream Translator](https://github.com/mark7903121/livestream-translator) | Real-time ko/ja/en livestream speech → Traditional Chinese subtitles, fully local | Whisper large-v3-turbo, HY-MT 7B, Chrome extension | v0.5.27, active |
| Taiwan Stock Research | 2330/4749 multi-model forecasting, frozen-rule backtesting, paper trading | Python, Cnyes/TWSE data, LLM analysts | private, daily |
| Multi-AI Orchestration | Quota-aware routing across Claude Code / Gemini / Cloudflare / local models | Python, headless agents | private, daily |
| Japan Travel Checklist | Curated food/shopping list from social posts, interactive checklist | Web app | private |

## Principles

- **Local-first**: private data stays on my machines; cloud only for public/batch work.
- **Free-first**: exhaust free tiers before paying; measure quota like money.
- **Verified, not vibes**: tests, backtests, and live-session logs before claiming it works.
