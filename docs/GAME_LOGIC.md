# Game logic

This is the deep dive into the part that matters most: the rules, the bot and the match flow. Everything here comes from the script in `index.html`.

## Constants

| Name | Value | Purpose |
| --- | --- | --- |
| `WIN_COUNT` | `5` | Round wins needed to win the match. |
| `beats` | `rock→scissors`, `paper→rock`, `scissors→paper` | What each move beats. |
| `icons` | four `#hand-...` references | Which SVG drawing to show. |
| `winMsgs` | 5 phrases | Shown when you win a round. |
| `loseMsgs` | 5 phrases | Shown when the bot wins a round. |
| `drawMsgs` | 4 phrases | Shown on a draw. |

## Rules

| You | Bot | Result |
| --- | --- | --- |
| Rock | Scissors | You win the round |
| Paper | Rock | You win the round |
| Scissors | Paper | You win the round |
| Same move | Same move | Draw |
| Anything else | | Bot wins the round |

- A **draw** adds nothing to either score. The round counter still goes up.
- The code also counts draws in `scores.d`. The screen never shows that number.
- The **first side to 5 round wins** takes the match. The code comment says "best of 5", but the rule it applies is "first to 5". A match needs at least 5 rounds and has no upper limit, because draws do not count.

## The bot

The bot picks one of the three moves with `Math.random()`. Each move has an equal chance. The bot has no memory and does not react to your moves. Streaks are possible, as with any random choice.

## Round flow and timing

```text
t = 0 ms      Player clicks a move. playing = true.
              Both hands change to the resting fist and shake.
t = 500 ms    Moves are revealed. Scores, message, dots, round counter update.
              If either side has 5 wins, a 600 ms timer starts.
              playing = false.
t = 1100 ms   Winner overlay appears (only if the match is decided).
```

The result message formats are:

- Draw: `DRAW! — ROCK` (a random draw phrase, then your move in capitals)
- Win: `NICE ONE! — rock beats scissors`
- Loss: `OUCH! — paper beats rock`

## Match end

`showMatchOver()` reads the scores and fills the overlay:

- Player wins: trophy icon, `<NAME> WINS!` in green.
- Bot wins: robot icon, `BOT WINS!` in red.
- Sub line: `MATCH COMPLETE — FIRST TO 5`.
- Score line, for example `5 – 2`.

**Play again** calls `newMatch()`, which hides the overlay and calls `resetMatch()`.

## Reset behaviour

`resetMatch()` sets the scores to zero, the round to 1, and `playing` to `false`. It puts both hands back to the resting fist, restores the "CHOOSE YOUR MOVE" message and clears the dots.

`goBack()` (the **Change name** button) swaps back to the name screen, clears the name field and calls `resetMatch()`.

## Names

`startGame()` trims the input, rejects an empty result, and converts the name to capitals. The field itself is capped at 18 characters by `maxlength`. The name is written to three labels with `textContent`. It is never stored.

## Timing edge cases

These come from reading the code. They are small and rare, and they do not break the page.

1. **Very fast extra click after the deciding round.** `playing` becomes `false` at 500 ms, but the overlay only appears at 1100 ms. A click in the first fraction of a second after the final reveal can start another round before the overlay reads the scores. The overlay can then show a score above 5, such as `6 – 2`.
2. **Reset during the 500 ms animation.** `resetMatch()` does not cancel the pending reveal timer. The round still finishes and adds a point to the fresh match.
3. **Change name during the 500 ms animation.** The same pending timer fires while the name screen is visible. The new session can then start with a point already on the board.
4. **Reset during the delay before the overlay.** The overlay timer still fires. It then reads scores of `0 – 0` and shows "BOT WINS!".

A fix for all four would be to keep the timer IDs and cancel them in `resetMatch()`, and to keep `playing` true until the overlay shows. This is on the [roadmap](../README.md#roadmap) as an idea.
