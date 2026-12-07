# Architecture

This page explains how Rock Paper Scissors is built. The short version: one HTML file, no server, no build.

## The big picture

```text
                 ┌────────────────────────────────────┐
                 │            Your browser            │
                 │                                    │
  GitHub Pages ──┼─► index.html                       │
  (static host)  │     ├─ <style>   CSS, theme, anims │
                 │     ├─ <svg>     hand drawings     │
                 │     ├─ <div>     3 screens         │
                 │     └─ <script>  game logic        │
                 │                                    │
  Google Fonts ──┼─► Bebas Neue, Rajdhani (fonts)     │
                 │                                    │
                 │   State lives in JS variables only │
                 └────────────────────────────────────┘
        No server code · No database · No cookies · No localStorage
```

The browser loads `index.html` from the host and the two fonts from Google Fonts. After that, everything happens in the page.

## Folder guide

| Path | What it is |
| --- | --- |
| `index.html` | The whole game: markup, styles and script. |
| `assets/` | Banner, screenshots and previews for the docs. The game does not use them. |
| `docs/` | Documentation. |
| `.github/` | Issue templates, PR template and funding file. |
| `LICENSE`, `NOTICE` | License text and attribution notice. |

## Inside `index.html`

The file has four parts, in this order:

1. **`<head>`** loads the fonts and holds all CSS in one `<style>` block. Colours are CSS variables in `:root` (`--gold`, `--red`, `--green`, `--bg`, `--panel` and others).
2. **Hidden SVG sprite.** A `display:none` SVG holds four `<symbol>` drawings: `hand-rock`, `hand-paper`, `hand-scissors` and `hand-wait`. The page draws them with `<use href="#hand-...">`.
3. **Three screens in the body:**
   - `#overlay`, the match winner popup (hidden by default).
   - `#login-page`, the name entry screen (shown first).
   - `#game-page`, the game (hidden until you start).
4. **`<script>`** holds the constants, the state and the functions.

### Screens and navigation

There is no router. The script switches screens by setting `style.display` on `#login-page` and `#game-page`. The overlay shows and hides with a CSS class (`.show`).

```text
 Name entry ──Start──► Game ──5th win──► Winner overlay
     ▲                  │  ▲                  │
     └──Change name─────┘  └───Play again─────┘
```

## State management

State is a handful of top-level variables in the script. Nothing is saved.

| Variable | Meaning |
| --- | --- |
| `playerName` | The player's name, in capitals. |
| `scores` | `{ p, b, d }`: player wins, bot wins, draws. |
| `round` | The round number shown in the round counter. |
| `playing` | `true` while a round is animating. Blocks extra clicks. |

The screen is updated by hand. The script writes to elements by `id` (for example `p-score`, `b-score`, `round-info`) and toggles CSS classes on the progress dots.

## Data flow for one round

1. The player clicks a move button. `play('rock')` runs.
2. If `playing` is already true, it stops. Otherwise it sets `playing = true`.
3. The bot picks a move at random.
4. Both hands switch to the resting drawing and shake.
5. After 500 ms, both real moves appear with a pop animation.
6. The script compares moves, updates `scores`, writes the result message, updates the score strip, the round counter and the dots.
7. If someone has 5 wins, a second timer shows the winner overlay 600 ms later.
8. `playing` is set back to `false`.

The full rules and timing are in [GAME_LOGIC.md](GAME_LOGIC.md).

## Errors and recovery

- **Empty name.** The login screen shows "Please enter your name to continue." and keeps focus in the field.
- **Fonts fail to load.** The CSS falls back to the browser's default sans-serif font. The game still works.
- **Page refresh.** Everything resets, because nothing is stored.
- **Stuck round.** There is no stuck state in normal use. **Reset match** sets `playing` back to `false`.

## Build and deploy

There is no build. The file you edit is the file you ship. The live demo is served from GitHub Pages. See the [Deploy section of the README](../README.md#deploy).

## Design decisions

- **One file.** It is easy to read, copy, host and fork. A reader can understand the whole game in one sitting.
- **No framework.** The game has three screens and about a dozen functions. A framework would add more than it removes.
- **Inline SVG hands.** No image requests, sharp at any size, and the colours can be set in the drawing itself.
- **CSS variables for the theme.** One place to change the colour scheme.
- **A `playing` flag.** It stops the player from starting a new round while the animation runs.
- **No storage.** The game has nothing worth saving. This also means nothing to leak and no consent banner to show.
- **A "login" that is only a name.** It gives the game a personal feel without accounts or data.
- **Trade-offs.** Inline scripts and handlers are simple but block a strict Content Security Policy. The two-timer round flow is simple but has small timing edge cases, listed in [GAME_LOGIC.md](GAME_LOGIC.md#timing-edge-cases).
