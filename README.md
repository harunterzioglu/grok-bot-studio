# Grok Bot Studio

Two long-running projects built and operated almost entirely with **Grok Bot**, using a team of specialised bots that work together as a virtual crew.

Independent creator, Istanbul.

---

## 1. THE LEGEND: animated YouTube series

A 2D anime-style drama about a small-town football team. Six episodes are in production.
Channel: https://www.youtube.com/@EFSANETheLegend

The whole post-production pipeline runs on Grok bots:

| Role | What it does |
|---|---|
| Lead editor (Kurgu Yönetmeni) | Plans each episode, writes frame-by-frame image prompts, keeps a 568-frame location catalogue for visual continuity across episodes |
| Scene & Continuity | Keeps recurring locations, characters and props consistent between episodes |
| Sync & Subtitles | Voice/picture sync and subtitles |
| Sound Design & Mix | Sound effects (CC0 / public-domain / synthesized only) and the final mix |
| Atmosphere & Colour | Grading and mood per scene |
| 2.5D Visuals | Parallax and camera moves on still frames |
| Montage & Export | Assembly and final renders |
| Quality Control | Reviews every frame and cut before it reaches me |

**Working rules the bots follow:** strict file naming (`EP#_AN###_B##_v#`), review gates before anything reaches the director, character faces only from approved character cards, one cinematic camera angle per shot, and nothing gets deleted without explicit approval.

## 2. ARGOS / PREDATOR: multi-agent trading analysis office (paused)

A virtual analysis office staffed by Grok bots:

- **Lead Analyst / Orchestrator**: runs the daily pipeline
- **Execution Auditor**: checks execution quality
- **Market Sentiment**: reads market and news sentiment
- **Backtest / QA Engineer**: validates strategies and reports

A mini PC pushes daily telemetry to a private Git repository. The bots validate it with SHA checks and a frozen config hash, then produce end-of-day reports. The project is paused while the series is the main focus, and I plan to resume it.

---

No code, keys or private data are published here. This repository only describes the setup.
