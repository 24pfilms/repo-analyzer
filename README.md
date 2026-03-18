# Repo Analyzer

A retro terminal-style dashboard that visualizes any GitHub profile — repos, languages, frameworks, activity patterns, and estimated coding hours.

**Live:** [https://24pfilms.github.io/repo-analyzer/](https://24pfilms.github.io/repo-analyzer/)

## How It Works

1. Enter a GitHub username (and optionally a personal access token for private repos)
2. The app fetches all repo data directly from the GitHub API
3. It analyzes languages, dependencies, frameworks, commit history, and activity patterns
4. Renders an interactive dashboard with charts, stats, and a full repo timeline

## Privacy

- **100% client-side** — no server, no backend, no data collection
- All API calls go directly from your browser to `api.github.com`
- Tokens are held in browser memory only and are never stored or transmitted to any third party
- Nothing persists after you close the tab

## Features

- Retro terminal boot sequence with randomized programmer jokes
- 9 color themes (green, blue, cyan, amber, pink, white, gray, red, violet)
- Repos created by month + cumulative growth charts
- Estimated weekly coding hours with intensity heatmap
- Framework and library detection (React, Vite, Tailwind, Next.js, etc.)
- AI/LLM SDK usage breakdown (Gemini, OpenAI, Anthropic, etc.)
- Language distribution with visual bars
- Most active repos by commit count
- Full repo table sorted newest-first with creation and last push dates
- Interactive hover tooltips on all charts

## Built With

One self-contained HTML file. No build step, no dependencies, no framework.

---

Made with love by [SquareCircleLabs.com](https://squarecirclelabs.com)
