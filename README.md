# vlravg - Valorant Stats Tracker 2026

> **A browser-based Valorant tracker that shows your average lobby rank, K/D splits, frequent duo partners, and total playtime, all backed by the HenrikDev API for live match data.**

[![Platform](https://img.shields.io/badge/Platform-Web-blue?style=flat-square)](https://github.com)
[![Updated](https://img.shields.io/badge/Updated-2026-red?style=flat-square)](https://github.com)
[![License](https://img.shields.io/badge/License-GPL--3.0-yellow?style=flat-square)](LICENSE)
[![Stars](https://img.shields.io/github/stars/nathanyoungiwme8861/vlravg-rank-kd-playtime?style=flat-square)](https://github.com/nathanyoungiwme8861/vlravg-rank-kd-playtime)

---

<p align="center">
  <a href="https://nathanyoungiwme8861.github.io/vlravg-rank-kd-playtime/">
    <img src="https://img.shields.io/badge/Download-vlravg%20Latest-brightgreen?style=for-the-badge" alt="Download vlravg">
  </a>
</p>

> **[Direct Download - vlravg](https://nathanyoungiwme8861.github.io/vlravg-rank-kd-playtime/)**

---

[Download Latest Build](https://nathanyoungiwme8861.github.io/vlravg-rank-kd-playtime/)

---

## What vlravg Does

vlravg is a compact web app for Valorant players who want more than a basic win-loss record. It turns match history into useful context by estimating the average rank in each lobby, summarizing kill/death performance from game to game, and showing which teammates appear most often in your queue history. Solo queue or duo play, it helps make your competitive results easier to read at a glance.

The app uses the HenrikDev API to fetch current match information, keeping the output aligned with your latest games. It is aimed at players who want meaningful trend data without digging through raw logs. Just type in your Riot ID and let vlravg present the numbers in a clear browser view.

---

## Highlights

- **Average Lobby Rank** - Displays the average rank across players in each match, adding context to every result.
- **K/D Breakdowns** - Breaks down kill/death ratio per match and shows recent averages.
- **Duos Tracking** - Surfaces the players you group with most and compares your results while queued together.
- **Playtime Tracking** - Tracks total hours, session duration, and how often you play over time.
- **Real-Time Data** - Refreshes stats through the HenrikDev API after each match.
- **Simple Web Interface** - Works entirely in the browser with no install process.
- **Lightweight & Fast** - Kept minimal for quick loads and fast stat lookups.

---

## Getting Started

Because vlravg runs in the browser, there is no conventional install flow. You can use the hosted version immediately or clone the repository if you want to open it locally:

```bash
git clone https://github.com/nathanyoungiwme8861/vlravg-rank-kd-playtime.git
cd vlravg
```

After that, open `index.html` in a modern browser. There is no build step and no server to configure.

---

## How to Use It

1. Open the vlravg page in your browser.
2. Enter your full Riot ID, including the tagline, for example `Player#NA1`.
3. Select the "Fetch Stats" button.
4. Review your average lobby rank, K/D breakdowns, duos list, and playtime.

Example workflow:
- After a ranked session, open vlravg and compare your average lobby rank to your current rating.
- Check your K/D from the last 10 games to identify slumps or hot streaks.
- Review your duos list to see which friends you perform best with.

---

## Settings

All preferences are kept in your browser's local storage, so there are no config files to manage. If you want to reset the tool or clear saved data, remove the browser cache for the vlravg page.

Advanced users can also adjust the API endpoint or request parameters in `script.js` if they have their own HenrikDev API key.

---

## Requirements

- A modern web browser (Chrome, Firefox, Edge, or Safari).
- An active internet connection to fetch match data from the HenrikDev API.
- A valid Valorant Riot ID (with tagline) to look up stats.
- No additional software, plugins, or runtime environments required.

---

## FAQ

**Where can I get help?**  
Open an issue in the GitHub repository and include the problem details, plus your browser and any error messages you see.

**How frequently does the data refresh?**  
Stats are updated each time you press "Fetch Stats", using the latest available match data from the HenrikDev API.

**Can I use my own API key?**  
Yes. Update the API key variable in `script.js` with your own HenrikDev API key. The default key may be rate-limited.

**Why is my newest match missing?**  
There may be a brief delay between the end of a match and when the API exposes it. Try again after a few minutes.

**Is anything stored on a server?**  
No. Data is pulled live from the API and displayed in your browser. Nothing is persisted on a server.

---

## License

GNU GPL v3.0 - see [LICENSE](LICENSE) for details.
