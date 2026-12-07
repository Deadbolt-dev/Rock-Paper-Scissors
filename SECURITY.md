# Security Policy

## Supported versions

| Version | Supported |
| --- | --- |
| 1.0.x | Yes |
| Older than 1.0.0 | No such release exists |

## Reporting a vulnerability

Please report security problems **privately**. Do not open a public issue.

1. Open the [private advisory form](https://github.com/deadbolt-dev/Rock-Paper-Scissors/security/advisories/new) on GitHub.
2. Describe the problem, the steps to repeat it, and the browser you used.
3. Add a screenshot or a short code sample if it helps.

If the form is not available, email **<ADD-SECURITY-EMAIL>** instead.

### What to expect

- **First reply:** within 7 days.
- **Fix or plan:** within 30 days. If a fix takes longer, you will get an update and a reason.
- **Credit:** you will be named in the changelog if you want, once the issue is fixed.

## Scope

This is a static, client-side game. It has no server, no accounts and no database.

**In scope**
- Script injection through the name field (cross-site scripting).
- Any way the page can run code it should not run.
- Any way the page can send player input to another site.
- Problems in the files in this repository, including `index.html`.

**Out of scope**
- Bugs in GitHub Pages, Google Fonts, or your browser.
- Attacks that need a modified copy of the page or access to your device.
- Social engineering or phishing against the maintainer.
- Bot behaviour, such as predicting its moves. The bot uses `Math.random()` and is not meant to be secure.
- Missing HTTP security headers. GitHub Pages does not let the project set them.
- Denial-of-service tests against the live demo.

## Security measures in place

- The player name is inserted with `textContent`, not `innerHTML`.
- The only `innerHTML` use inserts fixed SVG references chosen by the code.
- Name input is trimmed, checked for empty values, and limited to 18 characters.
- The game stores nothing and sends no data. It sets no cookies and uses no `localStorage`.
- The only external request is to Google Fonts for two fonts.

**Known limit:** the page uses inline scripts and inline event handlers. It can not run under a strict Content Security Policy as it is written.

## Safe harbor

If you follow this policy and act in good faith, the maintainer will not take legal action against you. Please do not access other people's data, disrupt the live demo, or share the problem publicly before it is fixed.

## For users

- Use the official [live demo](https://deadbolt-dev.github.io/Rock-Paper-Scissors/) or your own copy from this repository.
- The game never asks for a password. If a page that looks like this game asks for one, leave it.
- The name field is only a display name. Do not enter personal details.
