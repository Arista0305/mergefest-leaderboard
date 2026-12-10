# The standings data

The MergeFest bot rebuilds this file a few seconds after anything changes, and the page fetches it every minute. Locally and on the published copy of `main` the page reads `mock/snapshot.json` (or `mock/empty.json`), which has the same shape but made-up people. Their handles have underscores, which GitHub doesn't allow, so none of them can be a real account.

```js
{
  "version": 1,
  "generatedAt": "2026-12-28T13:10:00.000Z",
  "event": { "start": "...", "end": "..." },
  "tiers": { "easy": { "points": 15 }, "medium": { "points": 30 }, "hard": { "points": 60 } },
  "contributors": [...],
  "issues": [...],
  "events": [...]
}
```

All times are ISO strings in UTC.

## contributors

Everyone registered, including people with no points yet, sorted by points.

| Field          |                                                                               |
| -------------- | ----------------------------------------------------------------------------- |
| `handle`       | GitHub handle                                                                 |
| `year`         | `1` or `2`                                                                    |
| `points`       | Total points                                                                  |
| `solved`       | Issues finished, by tier: `{ "easy": 2, "medium": 1, "hard": 0 }`             |
| `lastPointsAt` | When their points last changed, or `null`. Ties go to whoever got there first |

## issues

Every issue with a difficulty label in the MergeFest repos.

| Field                            |                                                  |
| -------------------------------- | ------------------------------------------------ |
| `repo`, `number`, `title`, `url` | Which issue                                      |
| `tier`                           | `easy`, `medium` or `hard`                       |
| `state`                          | `open` or `closed`                               |
| `claimedBy`                      | Handle of whoever has it, or `null` if it's free |

## events

Every change to anyone's points, oldest first. Replaying them gives the standings at any moment.

A merged pull request:

```json
{
  "type": "merged",
  "handle": "riya_k",
  "points": 30,
  "at": "...",
  "repo": "demo-map",
  "issue": 12,
  "pr": 104,
  "tier": "medium"
}
```

A manual change by the maintainers (can be negative):

```json
{ "type": "adjustment", "handle": "riya_k", "points": 10, "at": "..." }
```

## After the sprint

An hour after the sprint ends the bot freezes the final standings in a second file with the same shape plus `"final": true`. The page shows that one once it exists.
