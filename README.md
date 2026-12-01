# space-c2ew

Source code for **LifeSpace** — a dark-mode personal tracker with a voice-enabled assistant called Mr. Bear.

This repository is a 1:1 mirror of the published site at `lifespace-c2ew.okou.app`, captured as clean source without the hosting platform's injected social meta tags.

## What it is

LifeSpace is a single-page personal workspace that tracks habits, a weekly timetable, fitness and calorie intake, and scheduled breaks — all in one app. A built-in assistant, Mr. Bear, can be spoken to and answers out loud.

## Features

| Area | What it does |
|---|---|
| **Overview** | Dashboard with stats, charts and daily summary panels |
| **Weekly Plan** | Week-by-week timetable of planned blocks with completion tracking |
| **Habit Grid** | Grid of habits tracked across the week |
| **Fitness & Calories** | Exercise logging alongside calorie tracking |
| **Breaks** | Scheduled break timer with badge counts |
| **Mr. Bear** | Voice assistant — speech recognition for input, speech synthesis for replies |
| **Portals** | Quick links out to Classroom, Drive, Teams, Outlook, Notion, Sparx Maths, BBC Bitesize, Carousel Learning and YouTube |
| **Accounts** | Multiple local profiles, each with its own isolated data set |
| **Settings** | Assistant provider/API key, weather location, theme and app preferences |

## Tech stack

- **Vanilla HTML, CSS and JavaScript** — no framework, no bundler, no build step, no dependencies
- **Single file**: `index.html` contains the markup, all styles and all application logic
- **Persistence**: `localStorage`, namespaced per account
- **Browser APIs**: `SpeechRecognition`, `speechSynthesis`, `fetch`

### Code layout inside `index.html`

The stylesheet is organised into six labelled sections:

1. Tokens & reset
2. App shell: sidebar / topbar / layout
3. Components (panels, stats, charts, tables, forms, chips)
4. Views: overview, week, habits, fitness, breaks, settings
5. Mr. Bear, onboarding, overlays, confetti
6. Responsive & motion

## Running locally

No installation required. Either open the file directly:

```bash
open index.html          # macOS
xdg-open index.html      # Linux
```

Or serve it over HTTP (recommended — some browser APIs, such as microphone access for Mr. Bear, require a secure or `localhost` origin):

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Configuration

No credentials are stored in this repository. Everything is entered at runtime in **Settings** and kept in your browser's `localStorage`:

- **Assistant provider and API key** — supports OpenAI, DeepSeek and OpenRouter compatible chat-completions endpoints
- **OpenWeatherMap API key** and location — used for the weather widgets

Optional third-party services called at runtime: OpenWeatherMap, Open-Meteo (weather and geocoding), BigDataCloud (reverse geocoding), and the AI provider you select.

## Notes

- `robots.txt` disallows all crawlers, matching the published site.
- Keys entered in Settings live only in your browser; they are never written to source files, so they cannot leak through commits.
- The app requires a modern evergreen browser.
