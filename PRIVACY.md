# Privacy Policy — MyTeam - Football Crest & Results

_Last updated: July 2026_

MyTeam - Football Crest & Results is a Chrome extension that shows your chosen football team's crest, league position, live score, and recent/upcoming fixtures in the browser toolbar.

## Short version

This extension doesn't collect, store, or transmit any personal data. It doesn't have accounts, doesn't use analytics or tracking, and doesn't show ads. The only data it stores is the list of teams you choose to follow, and that stays on your own device.

## What data is stored, and where

The only information this extension stores is:

- The team(s) you select to follow (name, crest URL, and the internal IDs needed to fetch their data)
- Which of your selected teams is set as "primary" (shown on the toolbar badge)
- A short-lived local cache of recent scores/fixtures/standings, used to avoid re-fetching data every few seconds

All of this is stored using Chrome's built-in `storage.local` API, on your own device. It is never synced to a server we control, because we don't run one — this extension has no backend. Nothing you select is linked to your identity, IP address, or browsing history.

## What data leaves your device

To show scores, fixtures, and standings, the extension makes requests to these public sports-data APIs and image CDNs:

- `site.api.espn.com` — match schedules, results, live scores, league standings
- `a.espncdn.com` — club crest images
- `www.thesportsdb.com` / `r2.thesportsdb.com` — team search and fixture data for lower-league and international teams
- `crests.football-data.org` — club crest images
- `flagcdn.com` — national flag images (used as a crest fallback)

These requests only ever include the public team/league identifiers needed to fetch that team's data (e.g. "get Premier League standings" or "get results for team 379"). They do not include your name, email, location, browsing history, or any other identifying information. These are the same kinds of requests any sports website makes when you load a scores page — this extension just makes them on your behalf and shows the result in the toolbar.

We don't control these third-party services and encourage you to review their own privacy policies if you have concerns about how they operate:

- [ESPN Privacy Policy](https://disneyprivacycenter.com/)
- [TheSportsDB](https://www.thesportsdb.com/)
- [football-data.org](https://www.football-data.org/)

## Permissions this extension requests, and why

- **storage** — to save your selected teams locally, as described above
- **alarms** — to periodically refresh scores/fixtures in the background at a sensible interval, instead of on every single click
- **Host permissions** (the domains listed above) — required to fetch crest images and match data from those services

No permission is used for anything beyond what's described in this document.

## Analytics, tracking, and ads

None. This extension does not use Google Analytics, Sentry, or any other analytics/crash-reporting service. It does not use cookies. It does not display ads. It does not sell or share data with advertisers, because it doesn't collect any data to sell in the first place.

## Data retention and deletion

Everything is stored locally in Chrome. To remove all data:

1. Open `chrome://extensions`
2. Find MyTeam - Football Crest & Results
3. Click **Remove**

This deletes your team selections and any cached data immediately. Nothing persists elsewhere, because nothing was ever sent elsewhere.

## Children's privacy

This extension does not knowingly collect data from anyone, of any age, because it does not collect personal data at all.

## Changes to this policy

If this policy changes, the update will be reflected in this file with a new "Last updated" date at the top. Significant changes (e.g. adding a new data-collection feature) will also be noted in the extension's Chrome Web Store listing.

## Contact

Questions or concerns about this policy or the extension's behavior can be raised via [GitHub Issues](../../issues) on this repository.
