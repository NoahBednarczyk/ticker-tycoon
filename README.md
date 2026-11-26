# Ticker Tycoon

A day-trading tycoon game that runs in the browser. Trade fictional stocks on the news, hire a team, move into bigger offices, and sell your firm for Stars that make every next run faster.

All companies are fictional and prices are simulated.

## Features

- Six fictional stocks with news-driven price moves, breaking headlines and market-wide events
- Buy, sell and (after an upgrade) short; win streaks pay a bonus
- Staff for passive income, 10 upgrades, 6 offices
- Prestige: sell your firm at $1M+ for Stars (+10% staff income each) and spend them on Legacy perks
- 14 trophies, lifetime stats, hot tips to catch, offline earnings
- Synthesized sound effects (no audio files), particles, screen shake, confetti
- Saves in the browser with `localStorage`

## Run locally

It's a single static file. Open `index.html`, or:

```bash
python3 -m http.server 8000
```

## Deploy

`render.yaml` deploys it as a Render static site (no build step).
