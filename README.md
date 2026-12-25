# Canasta Scorekeeper 1.2

A static, mobile-first progressive web app for the family's custom Canasta scoring. No backend, dependencies, API keys, accounts or build step.

## Publish with GitHub Pages (willeycd)
1. Sign in to GitHub and create a new public repository named `canasta-scorekeeper` at https://github.com/new. Initialize it with a README if desired.
2. Unzip the web package. Upload its contents directly into the repository root (not the zip and not a containing folder). The root must contain `index.html`, `sw.js`, `manifest.webmanifest`, both PNG icons, and optionally `.nojekyll` and this README. Commit to `main`.
3. Open repository **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, branch `main`, folder `/(root)`, then Save. If HTTPS is offered, enforce HTTPS.
4. Once deployment succeeds, the expected address is https://willeycd.github.io/canasta-scorekeeper/ (assuming that repository name, account and default Pages URL). Open the actual URL shown in Settings > Pages.
5. On iPhone, open the URL in Safari, tap Share (or Page Menu > Share), choose Add to Home Screen, enable Open as Web App if shown, then Add. Open once online so the service worker can cache the app. Try a new test game, close/reopen, then try airplane mode to verify offline behavior.

Official guide: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## Use
- Teams: enter two team names and four players in rotation order. Select Player 1's teammate (default Player 3) and save frequent lineups. Open Teams directly from the Score screen or bottom navigation. New games open team setup.
- Settings: customize the score entry labels (Main Points and Bonus Points by default). Existing generic labels are migrated automatically; custom labels and saved games are retained.
- Score: enter Main Points and Bonus Points (or customized labels) per team, optionally use the card calculator to replace a selected entry, and record the hand.
- History: edit or delete current-game hands. All totals and the winner recalculate.
- At 20,000 or more, the higher team wins; an exact tie continues. For a tie at or above 20,000, agree on the meld threshold manually (none was supplied in the original workbook).
- Games: view completed results and lifetime player wins/losses on this device. The current completed game is visible immediately and becomes an archive record on starting a new game. Correct scores before archiving; saved games can be viewed, shared or deleted. The archive date is the date the game is moved to the archive. Names are matched case-insensitively; choose distinct names. Changing names or loading a lineup changes the current game, so do this before beginning unless correcting a mistake.
- Share results uses the device share sheet when available, with copy/manual fallback.
- Card calculator values (5, 10, 20, 50) are conventional starting values only, editable for each calculation. Special red-three rules, bonuses and penalties are not inferred; use custom points or signed entries.

## Data and updates
Data stays in local storage of each browser/installed app. It is not uploaded to GitHub, does not sync between phones or between native and web apps, and can be lost if site data or the installed app is cleared. The public repository contains only app source and generic example scores. Use one phone as the table's scorekeeper if you want one consistent history. v1 web data on the same origin is retained. If moving from a preview or different website, scores do not migrate automatically.

To update: replace changed files in the same repository, commit to main, and allow Pages to redeploy. Increment the cache identifier in sw.js when releasing new versions. The current version tries the network first for navigation and falls back to the cached page when offline.

## Validation
Tested with Chromium at a 390px mobile viewport using injected local storage: original sample scores, thresholds, editable labels, lineup saving, card calculator, tie/win, correction, standings, archive and storage serialization. Actual service-worker caching, iPhone Safari and the deployed GitHub site remain to be verified. Native app is packaged separately.
