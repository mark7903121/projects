# Mark Tsai — Local-first AI Builder
I build local-first AI tools and test them on real use.
## Weverse LIVE Real-Time Translator
Chrome extension + local backend translating Korean/Japanese/English livestreams into Traditional Chinese in real time. Whisper large-v3-turbo + HY-MT 7B fully local on an RTX 3060 Ti. Language locking (ko>ja>en), speculative recognition, speaker diarization, fan-glossary system, hallucination guards. 26 versions shipped, tested on real K-pop livestreams.

Code: https://github.com/mark7903121/weverse-live-translate
## Taiwan Stock Research System (2330 / 4749)
Multi-model forecasting with P10/P50/P90 cones, frozen-rule backtesting, paper trading, volatility-based position sizing, stop-loss and drawdown controls.
## Multi-AI Orchestration
Muse dispatching headless Claude Code, Gemini API and Cloudflare Workers AI in parallel for design reviews, code audits and batch processing, with quota-aware task routing.
## What I want to build with Grok
A real-time X sentiment layer via x_search for stock signals and K-pop livestream events, evaluated through backtesting and paper trading before trusting it. Structured feedback on latency, tool-call failures and search quality across two workloads: fast-moving fan events and financial research.
