# Features

Every feature you can see or use, from the player's point of view. For the rules and timing, see [GAME_LOGIC.md](GAME_LOGIC.md).

## Getting started

### Name entry screen
- A badge reads **CLASSIC ARCADE**, above the title **ROCK PAPER SCISSORS**.
- Three hand drawings (rock, paper, scissors) sit under the title, tilted like a fan.
- Type a name in the box. The placeholder reads "e.g. Alex".
- The name can be up to **18 characters**.
- Press **START GAME** or the **Enter** key to begin.
- If the box is empty, a red message asks you to enter a name. The cursor stays in the box.
- Your name is shown in **capitals** during the game.

This is not a real login. There is no password and no account.

## Playing

### Choose a move
- Three buttons: **Rock**, **Paper**, **Scissors**. Each shows a hand drawing and a label.
- The buttons lift and glow gold when you hover over them.
- Click one to play a round against the bot.

### The arena
- Your hand is on the left, the bot's hand on the right, facing each other.
- Both hands start as a resting fist.
- When you click, both hands shake for half a second. Then the real moves pop into view.

### Result message
- A line under the arena tells you what happened.
- **Green** for a win, **red** for a loss, **gold** for a draw.
- It names the moves, for example "rock beats scissors".
- The wording changes from round to round.

### Scores and progress
- A **score strip** shows your wins and the bot's wins in large numbers.
- **Five dots** per side fill in as each side wins rounds. Your dots glow green. The bot's glow red.
- A **round counter** (for example "RND 3") shows the round you are about to play.

## Winning a match

- The first side to **5 round wins** takes the match.
- Draws do not count toward the 5.
- A **winner overlay** pops up with a trophy (you won) or a robot (the bot won), the winner's name, and the final score.
- Press **PLAY AGAIN** to start a new match with the same name.

## Controls

| Control | What it does |
| --- | --- |
| **START GAME** / Enter | Starts the game from the name screen. |
| **Rock / Paper / Scissors** | Plays one round. |
| **RESET MATCH** | Sets scores and round back to the start. Keeps your name. |
| **← CHANGE NAME** | Goes back to the name screen and starts fresh. |
| **PLAY AGAIN** | Closes the winner overlay and starts a new match. |

## Look and feel

- Dark theme with gold, green and red accents.
- A faint grid and soft colour glows in the background.
- Two fonts: Bebas Neue for headings and numbers, Rajdhani for body text.
- Smooth animations: shake, pop-in, fade-in and hover effects.

## Works on any screen

- The layout is fluid and never wider than 520 px, so it suits phones and tablets and sits centred on desktop.
- Buttons are large enough to tap.

## What it does not have

- No sound.
- No saved scores or history. A refresh starts from the name screen.
- No difficulty levels. The bot is purely random.
- No two-player mode.
- No keyboard shortcuts for the moves yet.
