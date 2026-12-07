<div align="center">

<img src="assets/banners/banner.png" alt="Rock Paper Scissors game banner" width="100%">

# Rock Paper Scissors

**A cyber-style Rock Paper Scissors game that runs in your browser.**

No install · No account · No build step · One HTML file

Open source under the [Apache License 2.0](LICENSE). Keep the credit. See [NOTICE](NOTICE).

[Live demo](https://deadbolt-dev.github.io/Rock-Paper-Scissors/) · [Features](docs/FEATURES.md) · [Report a bug](https://github.com/deadbolt-dev/Rock-Paper-Scissors/issues/new?template=bug_report.md) · [Request a feature](https://github.com/deadbolt-dev/Rock-Paper-Scissors/issues/new?template=feature_request.md)

![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![Hosting](https://img.shields.io/badge/hosted%20on-GitHub%20Pages-222222?logo=github&logoColor=white)
![Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen.svg)
![Build](https://img.shields.io/badge/build%20step-none-brightgreen.svg)
![Version](https://img.shields.io/badge/version-1.0.0-informational.svg)

</div>

---

## Why Rock Paper Scissors?

Rock Paper Scissors is a small game. This version keeps it small on purpose.

- The whole game is **one file**: `index.html`. HTML, CSS and JavaScript live together.
- It has **no dependencies** and **no build step**. Open the file and play.
- It looks like a late-night arcade: dark panels, gold and neon accents, animated hands.
- The hands are **inline SVG drawings**, so there are no image files to load.

You play against a bot. The first side to **5 wins** takes the match.

## Screenshots

> Images are placeholders for now. See the [screenshot checklist](assets/screenshots/README.txt).

<table>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop-login.png" alt="Name entry screen with the title, three hand icons and a Start Game button">
      <br><sub>Name entry screen</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop-game.png" alt="Game screen showing score, the arena with two hands, and Rock, Paper and Scissors buttons">
      <br><sub>Game screen, mid-match</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="assets/screenshots/desktop-match-over.png" alt="Match winner overlay with a trophy and the final score">
      <br><sub>Match winner overlay</sub>
    </td>
    <td align="center" width="50%">
      <img src="assets/previews/mobile-game.png" alt="The game screen on a phone">
      <br><sub>On a phone</sub>
    </td>
  </tr>
</table>

## Features

**Gameplay**
- Play Rock, Paper or Scissors against a bot.
- First to 5 round wins takes the match.
- Draws replay the round and do not add to the score.
- A winner overlay shows the final score and a **Play again** button.

**Interface**
- Name entry screen. Names are capped at 18 characters and shown in capitals.
- Score strip, five-dot progress meters for each side, and a round counter.
- Animated hand shake, reveal pop, and colour-coded result messages (win, lose, draw).
- **Reset match** and **Change name** buttons.

**Platform**
- Works on desktop, tablet and phone. The layout is fluid and capped at 520 px wide.
- No sign-in. The "login" screen only asks for a display name.

Full details are in [docs/FEATURES.md](docs/FEATURES.md). The rules and timing are in [docs/GAME_LOGIC.md](docs/GAME_LOGIC.md).

## Your data and privacy

- The game **does not store anything**. There is no `localStorage`, no cookie and no database. Refresh the page and everything resets.
- Your name stays in the page's memory while you play. The game never sends it anywhere.
- The code contains **no analytics and no tracking scripts**.
- Two outside parties are still involved when you load the page:
  - **Google Fonts.** Your browser downloads two fonts (Bebas Neue and Rajdhani) from Google. Google receives that request.
  - **GitHub Pages.** The live demo is hosted there, so GitHub serves the page.

If you want zero third-party requests, download the fonts and host them yourself. See [docs/TECH_STACK.md](docs/TECH_STACK.md).

## Tech stack

| Layer | Choice |
| --- | --- |
| Markup | HTML5 |
| Styling | Plain CSS (custom properties, grid, flexbox, animations) |
| Logic | Plain JavaScript, no framework |
| Graphics | Inline SVG `<symbol>` hands |
| Fonts | Bebas Neue, Rajdhani (Google Fonts) |
| Hosting | GitHub Pages (inferred from the demo URL) |
| Build and tests | None |

More in [docs/TECH_STACK.md](docs/TECH_STACK.md).

## Deploy

The project is a static site. There is nothing to build.

**GitHub Pages (the host used by the live demo)**

1. Push the repository to GitHub, with `index.html` in the repository root.
2. Open the repository, then **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose branch `main` and folder `/ (root)`. Click **Save**.
5. Wait a minute or two. GitHub shows the site URL at the top of the Pages settings.

**Any other static host**

Upload `index.html`. Nothing else is needed.

**Run locally**

There are no scripts. Double-click `index.html` to open it in your browser. If you prefer a local server, any static server works. One example, if you have Python installed:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Security

This is a client-side game with no accounts, no server and no stored data. The main safeguards in the code:

- The player name is written to the page with `textContent`, not `innerHTML`. A name like `<script>` shows as plain text.
- The only `innerHTML` use inserts fixed SVG references that the code controls.
- Name input is trimmed, must not be empty, and is limited to 18 characters.

The page uses inline scripts and inline event handlers, so it can not run under a strict Content Security Policy as it stands. To report a problem, read [SECURITY.md](SECURITY.md).

## Project structure

```text
.
├── .github/                  Issue and pull request templates, funding file
├── assets/                   Banner, screenshots and previews (images go here)
├── docs/                     Detailed documentation
│   ├── ARCHITECTURE.md       How the single file is organised
│   ├── FAQ.md                Common questions and known limits
│   ├── FEATURES.md           Every feature, from the player's view
│   ├── GAME_LOGIC.md         Rules, bot, match flow and timing
│   └── TECH_STACK.md         Technologies, fonts and licenses
├── index.html                The entire game (HTML, CSS, JS)
├── AUTHORS.md                Creator and credits
├── CHANGELOG.md              Version history
├── CODE_OF_CONDUCT.md        Community rules
├── CONTRIBUTING.md           Contribution policy
├── LICENSE                   Apache License 2.0
├── NOTICE                    Attribution notice (keep it with copies)
├── README.md                 This file
└── SECURITY.md               How to report a security problem
```

## Roadmap

*Ideas, not promises. Nothing here is scheduled.*

- [ ] Keyboard shortcuts (R, P, S) for the three moves
- [ ] Screen-reader labels for the hand icons and live result announcements
- [ ] Respect the "reduce motion" browser setting
- [ ] Self-host the fonts, so the page makes no third-party requests
- [ ] Block extra moves in the short delay before the winner overlay
- [ ] Optional sound effects
- [ ] Optional saved scoreboard, kept only in the browser

## Contributing

This project is **not accepting contributions** right now. You are free to fork it under the license. Bug reports are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) for the details.

## License

The code is licensed under the [Apache License 2.0](LICENSE). In plain words: you can use, change and share it, including for commercial work. You **must keep the copyright notice and the [NOTICE](NOTICE) file** with your copies, and state any changes you made.

The project **name, any logo, and the artwork** (banner, screenshots, previews) are **not** covered by the code license. Do not use them to suggest your fork is the official project.

## Author

Created by **<ADD-AUTHOR-NAME>** ([@deadbolt-dev](https://github.com/deadbolt-dev)). See [AUTHORS.md](AUTHORS.md).

## Disclaimer

This software is provided "as is", without warranty of any kind. See the [LICENSE](LICENSE) for the full terms. The game is for fun and uses a random bot. It is not for gambling.
