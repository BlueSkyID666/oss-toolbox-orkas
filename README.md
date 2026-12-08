# OSS Toolbox

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/qiubite0/oss-toolbox/pulls)

A curated personal toolbox of favorite open-source apps, developer CLIs, and AI agent skills that I actually test and use in day-to-day workflows.

> **Curation principle:** Practical, local-first when possible, low overhead, and zero bloat. Tools only move from **Watchlist** into the main list after real hands-on verification.

---

## Contents

- [AI Coding & Code Quality](#ai-coding--code-quality)
- [Media & Video](#media--video)
- [Desktop & Productivity](#desktop--productivity)
- [Watchlist](#watchlist)
- [Quick Install Guide](INSTALL.md)

---

## AI Coding & Code Quality

| Project | Category | Why I Use It | Quick Start |
| :--- | :--- | :--- | :--- |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | AI Code Review CLI | Hybrid deterministic pipeline + LLM line-level code review (`ocr`). Supports **Delegation Mode**, letting your existing coding agent handle review reasoning with zero extra API keys, plus custom per-repo review rules. | `npm install -g @alibaba-group/open-code-review` |

---

## Media & Video

| Project | Category | Why I Use It | Quick Start |
| :--- | :--- | :--- | :--- |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Local Video & Audio Toolkit | 41 typed FFmpeg tools wrapped in a strict `probe -> edit -> check -> verify` workflow. Pure local execution (Python stdlib + local FFmpeg), zero cloud dependency, great for trimming, reframing, subtitles, loudness normalization, and quick exports. | `npm install -g ffmpeg-skill` |

---

## Desktop & Productivity

*Reserved for vetted desktop utilities, automation tools, and CLI wrappers as they are documented here.*

---

## Watchlist

Promising open-source projects worth tracking before committing to daily use:

| Project | Category | Notes |
| :--- | :--- | :--- |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | Research Skill | Aggregates and scores discussions from the past 30 days across Reddit, X, Hacker News, GitHub, and YouTube. Useful for fast ecosystem pulse checks when tracking English-language tech communities. |
| [Orkas](https://github.com/Orkas-AI/Orkas) | Desktop & Productivity | MIT-licensed desktop workspace that coordinates AI agents for research and document workflows and keeps working files with each project. |

---

## Setup & Notes

See [INSTALL.md](INSTALL.md) for concise installation steps, Skill-only setup tips (without spinning up unnecessary background MCP daemons), and verification commands.

## License

[MIT](LICENSE)
