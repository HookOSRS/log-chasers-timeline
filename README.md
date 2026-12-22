# Log Chasers Timeline

Tracks the collection log progress of the Old School RuneScape clan **Log Chasers**
([TempleOSRS](https://templeosrs.com) group 2802).

**Site:** https://hookosrs.github.io/log-chasers-timeline/

Once a day, a job downloads every member's collection log from TempleOSRS, works out what changed
since the previous day, and commits the result to this repository as JSON. The site is a single
static page that reads those files. There is no server or database.

```
members sync in game → TempleOSRS → download.js (GitHub Actions) → data/*.json → index.html (GitHub Pages)
```

## The site

| Page | What it shows |
| --- | --- |
| **Timeline** | Every snapshot in which someone gained items, with who got what. |
| **Members** | Each member's own snapshots. Pick any two to compare them. |
| **Events** | Items gained by the participants during a clan event. |
| **Collection log** | The in-game collection log interface, for the whole clan combined. |

### How the collection log counts

- Each year starts empty. Only items gained during that year count, and amounts are clan totals.
- Picking a month shows the year up to the end of that month (UTC).
- A gain is placed by the member's sync times. If their previous sync was in one year and the next in
  another, there is no way to tell when the items were obtained, so they count in neither year.
  Older snapshots without sync times use the time of the snapshot instead.
- A page turns green when the clan has obtained every item on it.
- The Gilded rank needs 90% of all unique items, rounded down to the nearest 25. It rises as new items
  are added to the game.
- Hovering over an item shows who got it, if the clan received 50 or fewer.

## Data collection

`download.js` does the following on each run:

1. Downloads the item names, the collection log layout and all members' item counts from TempleOSRS.
2. Rebuilds each member's previous item counts from their history file.
3. Records every count that went up as a gain, along with the member's previous and current sync times.
4. Adds the run to `data/clan_history.json`, and updates the history of each member who gained items.

Things to know about the numbers:

- **Members have to sync.** Gains appear only after a member's log has been updated on TempleOSRS. If
  someone syncs after two weeks, all of their gains land in that day's snapshot.
- **First appearance is a baseline.** The items a member already has when first seen are their starting
  point, not gains.
- **Failed downloads add no snapshot.** If the item names or member logs can't be downloaded, the run is
  skipped, and the next successful run picks up the gains. If only the layout fails, the old one is kept.

### Schedule

The [Daily Snapshot](.github/workflows/daily-download.yml) workflow runs the script and commits any
changes in `data/`. Its built-in schedule is turned off. Instead, it is started from outside through
the GitHub API, normally around 01:00 UTC. It can also be started by hand from the Actions tab.

### Files in `data/`

| File | Contents |
| --- | --- |
| `clan_history.json` | All runs: members who joined or left, items gained and sync times. |
| `members/<player>.json` | One member's history. Each snapshot stores only the counts that changed. |
| `items.json` | Item names by id. |
| `categories.json` | Collection log tabs, pages and the items on them. |
| `last_sync.json` | When each member last synced, as of the latest run. |
| `group_clogs/2802.json` | An old raw API response. The script no longer updates it. |
| `events.json` | Clan events, edited by hand. |

In member files, a count of `0` means TempleOSRS stopped reporting the item.

## Adding an event

Add an entry to `events` in `data/events.json`:

```json
{
  "name": "Example event",
  "description": "Optional text",
  "start": "2026-06-19T16:00:00",
  "end": "2026-06-21T23:59:00",
  "players": ["Player One", "Player Two"],
  "items": [4151]
}
```

- Times are in UTC, written without a time zone.
- Names in `players` must match those in `clan_history.json`, including capital letters. Leave `players`
  out to include everyone.
- `items` is an optional list of item ids. Leave it out to include all items.
- The first snapshot within the event is the starting point, and gains are counted from the ones after
  it. An event therefore needs at least two snapshots between its start and end.

## Running locally

Requires Node.js 18 or newer. There are no dependencies to install and no build step.

```sh
npm start          # serve the site locally
npm run download   # take a new snapshot (changes files in data/)
```

Opening `index.html` directly from disk doesn't work, because browsers block it from loading the data.

## Credits

Collection log data comes from [TempleOSRS](https://templeosrs.com), item icons from
[RuneLite](https://runelite.net), and the RuneScape fonts from RuneStar (CC0).
