# MergeFest leaderboard

The live standings page for MergeFest 2026, IMG's open-source sprint for 1st and 2nd years at IIT Roorkee.

- Live: https://mergefest.channeli.in/leaderboard/
- [Preview of `main` with made-up data](https://imgiitroorkee.github.io/mergefest-leaderboard/)

It's a plain HTML, CSS and JavaScript page with no build step. The MergeFest bot publishes the standings as JSON, and this page only displays them. Points are never worked out here.

## Running it

You need Node.js 22 or newer.

```sh
npm install
npm start
```

Then open http://localhost:8080. Outside the real MergeFest site the page always uses the made-up data in `mock/`, so you never need the bot or any real data. See [docs/data.md](docs/data.md) for what's in it.

## Branches

- `main` is where pull requests go. Every merge updates the preview.
- `production` is what the live site serves. Maintainers move it forward from `main` once a batch of changes has been checked.

## Contributing

This repo is part of MergeFest. See [CONTRIBUTING.md](CONTRIBUTING.md).
