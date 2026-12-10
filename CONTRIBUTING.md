# Contributing

Everyone taking part in MergeFest will check this page, most of them on a phone, so keep it fast and easy to read.

## Setup

You need Node.js 22 or newer.

```sh
npm install
npm start
```

Open http://localhost:8080. A few URL options help you check other states:

- `?phase=before` shows the countdown from before the sprint starts
- `?phase=over` shows the page after the sprint ends
- `?mock=empty` shows everyone registered but nobody with points yet

Before pushing, run `npm run format` and `npm run check`.

## Where the data comes from

The page reads one JSON file that the MergeFest bot publishes. Locally and in previews it reads `mock/snapshot.json` instead, which is made up. [docs/data.md](docs/data.md) lists every field.

Work only from those fields. Don't add other data sources, a backend, logins or trackers, and don't calculate points in the page. If a feature needs data the bot doesn't publish, say so on the issue and a maintainer will decide.

## Picking an issue

Comment `/claim` on an open issue to take it. The MergeFest bot assigns it to you, or tells you why it can't. If the issue asks for a proposal, post your plan as a comment first and wait for a maintainer to agree.

## Pull requests

- One issue per pull request, from a branch in your fork. The pull request must close that issue (`Closes #12`), and you must be assigned to it.
- The title says what the pull request does, e.g. "Add a podium for the top three". It becomes the commit message when merged, so leave out issue numbers and prefixes like `feat:`.
- If it isn't finished yet, open it as a draft. You still get a preview link.
- Add or update tests in `test/` if you change how anything is ranked or computed.

Every pull request needs screenshots at desktop and phone width (before and after, if you changed something that was already there).

A bot comments a preview link on your pull request a few minutes after you open it. Check your change there, ideally on your phone too.

You can use AI tools, but say which ones in the pull request, and be ready to explain your code.
