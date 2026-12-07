# FAQ

## The basics

### What is this?
A browser game of Rock Paper Scissors against a bot. It has a dark, arcade look. The whole game is one HTML file.

### How do I play?
Open the [live demo](https://deadbolt-dev.github.io/Rock-Paper-Scissors/). Type a name. Press **Start Game**. Pick Rock, Paper or Scissors. The first side to 5 round wins takes the match.

### Is it free?
Yes. It is open source under the [Apache License 2.0](../LICENSE).

### Can I use it in my own project or sell it?
Yes. The license allows commercial use. You must keep the copyright notice and the [NOTICE](../NOTICE) file, and say what you changed. The name, logo and artwork are not covered. See the README's [License section](../README.md#license).

### Do I need to install anything?
No. Open the page in a modern browser. To use it offline, save `index.html` and open it. Fonts will fall back to a plain font without a connection.

## Setup and your data

### Does the game save my name or score?
No. Nothing is saved anywhere. Refresh the page and you start again at the name screen.

### Is my name sent anywhere?
No. The game keeps it in the page's memory and shows it on screen. There is no server code that could receive it.

### Does it track me?
The code has no analytics and no cookies. Your browser does load two fonts from Google Fonts, so Google receives that request. GitHub serves the page. See [Your data and privacy](../README.md#your-data-and-privacy).

### How do I run my own copy?
Download the repository and open `index.html`. To publish it, follow the [Deploy steps](../README.md#deploy).

### Why does the page look different offline?
The two fonts come from Google. Without a connection, the browser uses its default sans-serif font. The game still works.

## Using the app

### Is it "best of 5"?
Not exactly. It is **first to 5 round wins**. A match needs at least 5 rounds and can run longer. Draws do not count.

### Do draws count?
They replay the round. They do not add to either score. The round counter still goes up. The code tracks draws internally but never shows them.

### Is the bot smart?
No. It picks Rock, Paper or Scissors at random, with equal chances. It does not learn from your moves.

### Why is my name in capitals?
The game converts it to capitals on purpose. The name box allows up to 18 characters.

### The round counter says "RND 6" after only five rounds. Is that a bug?
No. The counter shows the round you are about to play. Draws also move it forward.

### Can I play with the keyboard?
Only partly. You can press **Enter** on the name screen. The move buttons are real buttons, so you can Tab to them and press Enter or Space. There are no single-key shortcuts yet.

### Does it work with a screen reader?
Partly. The buttons have text labels. The hand drawings in the arena have no text description, and the result message is not set up to be announced automatically. Better support is on the [roadmap](../README.md#roadmap).

### Why did my score show 6 – 2 (or the wrong winner)?
This is a known timing edge case. A very fast click right after the deciding round, or pressing Reset or Change name during a round, can confuse the counters. See [GAME_LOGIC.md](GAME_LOGIC.md#timing-edge-cases).

### Is there sound, two-player mode or difficulty settings?
Not at the moment.

## Project

### Who made it?
See [AUTHORS.md](../AUTHORS.md).

### Can I contribute?
Not right now. The project is not accepting pull requests. Bug reports are welcome. See [CONTRIBUTING.md](../CONTRIBUTING.md).

### How do I report a bug or a security problem?
For bugs, use the [bug report form](https://github.com/deadbolt-dev/Rock-Paper-Scissors/issues/new?template=bug_report.md). For security problems, follow [SECURITY.md](../SECURITY.md). Do not post security problems in a public issue.

### Where can I see what changed between versions?
In the [CHANGELOG](../CHANGELOG.md).

### Can I fork it and change it?
Yes. Keep the license notice and the NOTICE file, and mark your changes. Please do not present your fork as the official project.
