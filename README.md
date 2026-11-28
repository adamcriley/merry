# 🎄 Cryptmas Advent Calendar

A daily cryptic-puzzle advent calendar. One new puzzle each day from **December 1 to December 24, 2026**. It's a single static web page with no build step, no accounts and no tracking.

## How it plays

- Only today's puzzle is playable. Missed days stay locked.
- Tap today's door to open it. The timer starts when the door opens.
- Each hint adds 30 seconds to your score. Lower is better.
- Finish a puzzle to see your time, your solve streak and the leaderboard.
- Use the share button to send your result (no spoilers) to friends.
- Progress and your name are saved in your own browser. Clearing site data resets them.

Open the "How to read a clue" panel on the page for the symbol key.

## Files

| File | Purpose |
| --- | --- |
| `cryptmas.html` | The whole game: page, styles, code and (scrambled) puzzle data |
| `README.md` | This file |
| `leaderboard-apps-script.gs` | Optional: the Google Apps Script that powers the leaderboard |

## Hosting on GitHub Pages

1. Put `cryptmas.html` in the root of the repo.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Choose your main branch and the `/ (root)` folder, then **Save**.
5. After a minute or two the site is live at `https://<your-username>.github.io/<repo-name>/`.

The file must be named `cryptmas.html` to load at the plain address. Any other name works too, but the link then has to include it (`.../cryptmas.html`).

## Setting up the leaderboard (one time)

The leaderboard stores scores in a Google Sheet through a small Apps Script web app. It is free.

1. Create a new Google Sheet.
2. Open **Extensions → Apps Script**, delete the starter code, and paste in the contents of `leaderboard-apps-script.gs`. Save.
3. Click **Deploy → New deployment**, choose the type **Web app**, and set:
   - **Execute as:** Me
   - **Who has access:** Anyone
4. Click **Deploy** and approve the permissions prompt.
5. Copy the **Web app URL**. It ends in `/exec`.
6. In `cryptmas.html`, find this line near the top of the script and paste the URL between the quotes:

   ```js
   const LB_URL="";
   ```

7. Commit the change. GitHub Pages republishes automatically.

If you change the Apps Script code later, use **Deploy → Manage deployments → Edit → New version**. The URL stays the same.

## Before sharing the link

- Confirm `const TEST_ENABLED=false;` in `cryptmas.html`. When it is `true`, anyone can open the test panel with `?test=1`.
- Open the live site, enter a name, solve a puzzle, and check that a row appears in your Google Sheet.
- Send the link on December 1. Before then the page shows a locked calendar.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Site shows a 404 | Check that Pages is enabled, that the file is named `cryptmas.html`, and wait a couple of minutes |
| Leaderboard is empty or says unavailable | Check that `LB_URL` is pasted correctly and that the Apps Script access is set to **Anyone** |
| Scores don't show up in the Sheet | Redeploy the Apps Script as a **New version** and make sure the URL in `cryptmas.html` matches |
| Someone lost their progress or name | Progress lives in their browser. A different browser, device or private window starts fresh |
| Wrong day shown | The calendar follows the player's device clock and date |

## A note on spoilers

The puzzle data inside `cryptmas.html` is scrambled, so the answers aren't readable in view-source. This keeps out casual peeking, but it is not real security. Anyone determined enough could still decode it. Please don't spoil it for others!

## Built with

Plain HTML, CSS and JavaScript. Mobile-first, works offline once loaded, and needs no frameworks or dependencies.
