# Contributing

Thank you for your interest in Rock Paper Scissors.

## Current policy: not accepting contributions

The maintainer is **not accepting pull requests** at this time. This keeps the project small and easy to look after. It is not a comment on your work. Pull requests may be closed without review.

This may change later. If it does, this file will say so.

## Ways you can still help

- **Report a bug.** Use the [bug report form](https://github.com/deadbolt-dev/Rock-Paper-Scissors/issues/new?template=bug_report.md). Say which browser and device you used.
- **Suggest an idea.** Use the [feature request form](https://github.com/deadbolt-dev/Rock-Paper-Scissors/issues/new?template=feature_request.md). Ideas are read, but there is no promise they will be built.
- **Report a security problem.** Do not open a public issue. Follow [SECURITY.md](SECURITY.md).
- **Fork it.** The [Apache-2.0 license](LICENSE) lets you change and share your own version. Keep the [NOTICE](NOTICE) file and the copyright notice.
- **Share it.** Tell a friend or star the repository.

## Before you open an issue

1. Search existing issues. Your problem may already be reported.
2. Try the [live demo](https://deadbolt-dev.github.io/Rock-Paper-Scissors/) in another browser to see if the bug repeats.
3. Check the [FAQ](docs/FAQ.md). Some behaviour is known and listed there.

## Project principles

These come from how the code is built. They explain why changes are kept small.

- **One file.** The whole game lives in `index.html`.
- **No dependencies, no build step.** Opening the file must be enough to play.
- **No stored data.** The game keeps nothing between visits.
- **Plain HTML, CSS and JavaScript.** No framework.

## If you fork the project

- **Run locally:** open `index.html` in a browser. There are no install or build commands.
- **Code style in the file today:** two-space indentation, `const` and `let`, small named functions, and CSS colours kept as variables in `:root`.
- **Take care with:** the round timing in `play()`. It uses two timers (500 ms and 600 ms) and a `playing` flag. See [docs/GAME_LOGIC.md](docs/GAME_LOGIC.md) before you change it.
- **Check your work by hand.** There are no automated tests. Play a full match, press **Reset match** mid-round, press **Change name**, and test on a narrow screen.

## License

The project is licensed under [Apache-2.0](LICENSE). If you ever contribute here, your contribution falls under the same license.

## Questions

Open an issue. Please be kind. This project follows the [Code of Conduct](CODE_OF_CONDUCT.md).
