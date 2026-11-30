TRADELOG — MONTHLY PAPER-TRADING JOURNAL

Files:
- index.html: complete single-page app. No framework or build step needed.

Run locally:
1. Open index.html in a modern browser.
2. Choose a month and starting capital.
3. Add completed practice trades. LONG/SHORT P&L, charges, win rate, capital, and charts calculate automatically.

Publish with GitHub + Vercel:
1. Sign in to GitHub and create a new PUBLIC repository, e.g. tradelog-journal.
2. Upload index.html to the repository root (top level), then commit.
3. Sign in to Vercel using GitHub.
4. Choose Add New -> Project, import the tradelog-journal repository.
5. Framework Preset: Other. Build Command: leave empty. Output Directory: leave empty or set "." if Vercel asks.
6. Click Deploy. Vercel gives you a live URL.
7. For future changes, edit index.html on GitHub and commit; Vercel redeploys automatically.

Important data note:
- Entries are stored only in localStorage in the browser/device that created them.
- The same live website opened on another device/browser will have separate, empty data.
- Clearing site data/browser storage can erase entries. Use Backup JSON regularly and keep the file somewhere safe.
- Export CSV downloads the selected month's trades.
- This is a journal for practice/paper trading, not a broker connection or trading signal tool.
