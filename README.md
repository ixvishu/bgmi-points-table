# BGMI Points Table

A free tournament website for BGMI tournaments and scrims, with an automatic points table. It's one HTML file: no install, no account and no server.

**Public pages:** Overview (tournament details, key stats, leader, top fragger, latest winner), Standings, Top Fraggers and Matches.
**Admin pages:** Teams & Setup (details, logo, teams, players, scoring) and Enter Results.

**Live:** https://bgmi-points-table.vercel.app

## Features

- **Teams & players:** paste your whole list at once (`Team Alpha: Viper, Ghost, Blaze, Storm`).
- **Configurable scoring:** standard 10-6-5-4-3-2-1-1 placement points plus 1 point per kill by default. Every value can be edited.
- **Fast result entry:** placement and kills for each player. Team kills add up automatically, and the same rank given to two teams is flagged.
- **Live standings:** sorted automatically, with tiebreakers: total points → chicken dinners → placement points → kills → rank in the latest match. You can also view standings after any earlier match.
- **Top Fraggers:** a player leaderboard with kills, points earned, best match, average, share of team kills, plus a highest-kills banner.
- **Sharing:** download the standings or top fraggers as a PNG image, copy them as formatted text for WhatsApp, or export a CSV.
- **Broadcast view:** a full-screen board that updates live, for OBS, screen share or a projector (`?view=broadcast`, `&board=players`, `&top=10`).
- **Backup / Restore:** save all data to a JSON file and load it on another device.

## Usage

Open `index.html` in Chrome or Edge, or use the live link, then:

1. **Teams & Scoring:** add teams and players.
2. **Enter Results:** add a match, then type each team's placement and each player's kills.
3. **Standings:** see the standings, export them, or open the broadcast view.

Data is saved in your browser's local storage, on the device you enter results on. Use **Backup** to keep a copy.

## Deploy

The site is hosted on Vercel and connected to this repository. Every push to `main` deploys to production automatically.
