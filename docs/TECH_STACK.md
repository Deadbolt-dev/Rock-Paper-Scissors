# Tech stack

## Overview

| Item | Details |
| --- | --- |
| Language | HTML5, CSS, JavaScript (no TypeScript) |
| Framework | None |
| Build tool | None |
| Package manager | None. There is no `package.json`. |
| Test framework | None |
| Graphics | Inline SVG |
| Fonts | Bebas Neue, Rajdhani (400, 600, 700) from Google Fonts |
| Hosting | GitHub Pages (inferred from the `github.io` demo URL) |
| Project license | Apache-2.0 |

Because there are no dependency files, there are no version numbers to list. The code runs in the browser as written.

## Runtime dependencies

The game has **no code dependencies**. The only outside resource is the font stylesheet:

| Resource | Purpose | License |
| --- | --- | --- |
| Google Fonts stylesheet (`fonts.googleapis.com`) | Delivers the two fonts | Service by Google. See Google Fonts terms. |
| Bebas Neue | Headings, buttons, big numbers | SIL Open Font License 1.1 (as listed on Google Fonts) |
| Rajdhani | Body text and labels | SIL Open Font License 1.1 (as listed on Google Fonts) |

Please check the license on each font page before you rely on this table for legal work.

## Development dependencies

None. You need a text editor and a browser.

## Browser features used

The page relies on standard web features in a modern, up-to-date browser:

- CSS custom properties (variables), Grid, Flexbox, `clamp()`, the `inset` shorthand, `backdrop-filter`
- CSS keyframe animations and transitions
- SVG `<symbol>` and `<use href="...">`
- JavaScript `const` and `let`, arrow functions, template literals
- DOM APIs: `getElementById`, `querySelector(All)`, `classList`, `addEventListener`, `setTimeout`

No browser support table is included, because the project has no cross-browser test results.

## Why this stack?

- **Plain HTML, CSS and JavaScript.** The game is small. Plain code is fast to load, easy to read and easy to copy.
- **Inline SVG.** The hands need no image files and stay sharp on every screen.
- **Static hosting.** No server work is needed. GitHub Pages is free and fits one file.

## Why no framework, bundler or database?

- **No framework (React, Vue and so on).** There are three screens and a few functions. A framework would be more code than the game.
- **No bundler.** There is one file. There is nothing to bundle.
- **No database or storage.** The game has no data to keep.
- **No tests framework.** The game is small and checked by hand. This is a trade-off. Automated tests would catch the [timing edge cases](GAME_LOGIC.md#timing-edge-cases).

## Self-hosting the fonts (optional)

To remove the Google request, download the two fonts, place them next to `index.html`, and replace the `<link>` tag with `@font-face` rules. Check the font licenses first.

## License summary

| Part | License |
| --- | --- |
| Game code | Apache-2.0 (see [LICENSE](../LICENSE)) |
| Bebas Neue, Rajdhani | SIL OFL 1.1 (per Google Fonts) |
| Docs and Code of Conduct text | Docs follow the project license. The Code of Conduct is adapted from the Contributor Covenant 2.1 (CC BY 4.0). |

## Trademarks

HTML5, CSS3, JavaScript, GitHub, GitHub Pages, Google Fonts and Shields.io are names and marks of their owners. This project is not affiliated with or endorsed by them. The project name, any logo and the artwork are not covered by the code license.
