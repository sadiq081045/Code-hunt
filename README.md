# CODE HUNT

Crack the secret 4-number code, with the AI or with friends online.
Made by Darkskills Technologies Ltd.

## Modes
- **Play vs AI**: you and the AI crack the code together (30 shared clicks). Scores show as locks opened out of 4.
- **Online Multiplayer**: 2 to 4 players in a private room with a team name (30 / 40 / 50 shared clicks). Winning teams go on the world leaderboard, ranked by clicks left.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole game (single file) |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Home Screen install and offline play vs AI |
| `database.rules.json` | Firebase Realtime Database security rules |
| `firebase.json` | Lets the Firebase CLI deploy the rules |

## Firebase
1. Realtime Database, then **Rules**: paste `database.rules.json` and publish. Or with the CLI: `firebase deploy --only database`.
2. The `databaseURL` in `index.html` must match your database URL.
3. The world leaderboard stays empty until the rules are published.

## Deploy
Upload this folder to Netlify (drag onto Deploys) or connect the repo. HTTPS is needed for install. When you publish a new version, bump `codehunt-v1` in `sw.js`.
