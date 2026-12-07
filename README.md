# CODE HUNT

Crack the secret 4-number code in every Nigerian state, from Abia to Abuja, and become a Certified Code Hunter.
Made by Darkskills Technologies Ltd.

## How the game works
- One mode: **Play**. 37 stages in school order (36 states, then FCT Abuja as the final stage). Clear a stage to unlock the next.
- Every stage hides a code of 4 numbers (1 to 9). Every tap costs 1 click. Wrong numbers are crossed out for that lock. Run out of clicks and you replay the same stage with a new code until you pass.
- Clicks per stage: 1-6 = 30, 7-12 = 25, 13-18 = 20, 19-24 = 15, 25-35 = 10, 36 = 8, 37 = 4.
- Stages where the clicks drop (7, 13, 19, 25, 36, 37) have a red tag on the map. Opening them plays a "30 to 25" countdown, and a full-screen version plays when the stage starts. It works even when the phone has reduce-motion turned on.
- You can reach the Main menu from the map, the in-game leave box, the result screen and the finale.
- Stars: 1 for passing, 2 and 3 for finishing in fewer clicks (cut-offs are shown on each stage screen).
- Clear Abuja to earn the **Certified Code Hunter** badge. You can then start a new game. The badge and your best leaderboard result stay.
- Leaderboard: top 10 players plus your own rank, ranked by states cleared, then stars.
- Progress is saved on the phone (localStorage). The player counter and leaderboard use Firebase.

## Files
| File | What it is |
|---|---|
| `index.html` | The whole game (single file) |
| `manifest.webmanifest`, `sw.js`, `icon-*.png` | Home Screen install and offline play |
| `database.rules.json` | Firebase Realtime Database security rules |
| `codeHuntConfig.json` | Optional: import into Firebase to change the click limits without updating the game |
| `firebase.json` | Lets the Firebase CLI deploy the rules |

## Firebase setup
1. Realtime Database, then **Rules**: paste `database.rules.json` and publish (or `firebase deploy --only database`).
2. Set the starting player count once: Data, add `codeHuntStats` with a child `players` set to your current number.
3. Optional: Data, three-dot menu, **Import JSON** into the node `codeHuntConfig` using `codeHuntConfig.json`. Edit `codeHuntConfig/limits` later to retune any stage (each value 4 to 60).
4. `codeHuntStats/stage/<n>/tries` and `wins` show how many attempts and clears each stage gets, so you can see where players get stuck.
5. The `databaseURL` in `index.html` must match your database URL.
6. Whenever you publish a new game file, change the version number in `sw.js` (`codehunt-v2` to `codehunt-v3`).
