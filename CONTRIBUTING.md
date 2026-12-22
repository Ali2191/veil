# Contributing to VEIL

Bug reports and small pull requests are welcome. For a larger change, open an issue first so we can agree on it.

## Set up

```sh
git clone https://github.com/Ali2191/veil.git
cd veil
npm install
```

## Before you open a pull request

```sh
npm test         # detectors and rules, needs Node 20 or newer
npm run e2e      # a real Chromium with VEIL loaded
```

The end-to-end tests need Chromium: run `npx playwright-core install chromium` once.

Keep each pull request to one change, and say in plain words what it does and how you tested it. Never commit real keys, tokens or personal data, including in test files.

## Reporting a missed or wrong detection

Say what you typed, what VEIL did and what you expected, and name the language and the site. Replace the real details with invented ones of the same shape.

VEIL must never make a network request. A pull request that adds one will not be accepted.
