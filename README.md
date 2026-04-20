# VibeBlog — Automated French Blog about VibeCoding

> 🇫🇷 Blog francophone automatisé sur l'écosystème du VibeCoding et des outils de développement assistés par IA.

---

## What is VibeBlog?

VibeBlog is an automated editorial pipeline that monitors, aggregates, verifies, and publishes French-language content about the **VibeCoding** ecosystem — the emerging movement of AI-assisted software development.

The blog covers tools like Claude Code, Cursor, Windsurf, Codex (OpenAI), Kilocode, Antigravity, Bolt, Lovable, Replit, and the broader AI coding landscape.

---

## How it works

The system is built around a **chain of specialized autonomous bots**, each handling a specific stage of the editorial pipeline:

| Bot | Role |
|-----|------|
| **Sentinel** | Monitors public sources (Reddit, RSS, YouTube, web search) for relevant signals |
| **Detective** | Deduplicates, verifies, and scores signals by relevance and quality |
| **Archivist** | Enriches validated signals with additional research and context |
| **Writer** | Generates full French-language articles using LLMs via OpenRouter |
| **Graphic** | Generates cover illustrations via image generation models |
| **Controller** | Sends drafts to the human editor via Telegram for approval |
| **Editor** | Publishes validated articles to WordPress via REST API |

The human editor reviews every article before publication through a Telegram bot interface — approving, rejecting, or requesting modifications.

---

## Reddit API usage

This project uses the **Reddit API in strict read-only mode** to monitor public discussions about AI coding tools across relevant subreddits:

- `r/ClaudeAI`, `r/ChatGPT`, `r/LocalLLaMA`, `r/cursor`, `r/webdev`, `r/programming`

**What the bot does:**
- ✅ Reads public posts and top-level comments
- ✅ Follows external links mentioned in posts
- ✅ Credits and links original Reddit posts as sources in published articles

**What the bot does NOT do:**
- ❌ No posting, commenting, or any form of interaction
- ❌ No voting or awards
- ❌ No user data collection or tracking
- ❌ No scraping of private/restricted communities
- ❌ No automated account management

Reddit content is used exclusively as **research material** for human-reviewed editorial production. All original sources are cited.

Operating account: `u/Putrid-Tailor-937`

---

## Tech stack

- **Backend:** Python 3.12+, FastAPI, Celery, Redis
- **Database:** PostgreSQL + pgvector
- **LLMs:** OpenRouter (text generation + image generation)
- **Search:** Brave Search API
- **Social monitoring:** Reddit API (PRAW), YouTube Data API
- **CMS:** WordPress REST API
- **Notifications:** Telegram Bot API
- **Infrastructure:** Docker Compose, Proxmox LXC, Cloudflare Tunnel

---

## Repository status

> **⚠️ This repository is a public project page. The source code is kept in a private repository.**
>
> The codebase is not publicly available at this time. This README exists to document the project's purpose, architecture, and intended use of third-party APIs for review purposes (including Reddit API access requests).
>
> For API access review or any inquiry: **alex@viblog.fr**

---

## License

All editorial content published on VibeBlog is © VibeBlog. The underlying automation system is proprietary and not open-sourced.

---

*Built with ☕ and a lot of AI tools — which is kind of the point.*
