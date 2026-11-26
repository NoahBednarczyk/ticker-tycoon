# Ticker Tycoon

A tower-building tycoon game that runs in the browser. Build a trading tower floor by floor, hire traders, ride the market news, and sell your tower for Stars that make every next run faster.

All companies are fictional and prices are simulated.

## Features

- A cutaway tower you build floor by floor, with a moving elevator and a day/night sky
- Six trading desks (sectors) to choose from, from calm Industry to wild Meme
- Money piles up on each floor: tap to collect, or hire a manager to collect for you
- Hire traders, level floors up (income doubles at levels 10, 25, 50 and 100)
- Market news makes sectors boom or slump
- Prestige: sell your tower after $1M earned for Stars (+10% income each) and spend them on Legacy perks
- 15 trophies, stats, hot tips, offline earnings
- Synthesized sound effects, particles, confetti
- Phone layout with a bottom tab bar
- Saves in the browser with `localStorage`

## Run locally

It's a single static file. Open `index.html`, or:

```bash
python3 -m http.server 8000
```

## Deploy

`render.yaml` deploys it as a Render static site (no build step).
