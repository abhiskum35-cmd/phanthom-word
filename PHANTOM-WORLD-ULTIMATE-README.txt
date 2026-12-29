PHANTOM WORLD — ULTIMATE EDITION (Phase 1)

FILES
- index.html
- style.css
- script.js

PHASE 1 FEATURES
- Phantom intro reveal animation.
- Responsive black-and-gold player dashboard.
- Guest player profile with username and avatar selection.
- Local device save for guest profile, XP, level, coins, streak, daily mission progress, achievements and game records/bests.
- Tic Tac Toe: 2-player and computer modes; Easy, Medium, Hard and Phantom (minimax) difficulty.
- Phantom Snake, Memory Vault and Reaction Rush retained and upgraded with rewards/best records.
- Sound toggle with generated Web Audio tones and a simple ambient synth bed. Audio begins only after the player enables sound (browser autoplay-safe).

IMPORTANT SCOPE NOTES
- Guest progress is stored in this browser/device using localStorage. It is not synced across devices and can be lost if site data is cleared.
- No fake Google/Facebook login, fake leaderboard, fake friends, or fake multiplayer has been added.
- Global leaderboard, friends/invites, online multiplayer, secure cross-device accounts, server-side match history and shop purchases need a real backend. Those are intentionally left for Phase 2 after a database project is configured.
- No private/service-role database key should ever be placed in these public GitHub Pages files.

GITHUB PAGES UPDATE STEPS
1. Open the repository that publishes https://abhiskum35-cmd.github.io/phanthom-word/ .
2. Open the repository's Code tab.
3. Upload these three files to the repository root: index.html, style.css, script.js.
4. Choose Replace for the existing files when GitHub asks.
5. Commit the changes to the branch configured for GitHub Pages (usually main).
6. Use this commit message exactly:
   Upgrade PHANTOM WORLD to Ultimate Edition Phase 1
7. Wait for GitHub Pages to publish, then hard-refresh the site (Ctrl+Shift+R on desktop; clear/reload the page on mobile).

BACKUP
Keep the previous three files before replacing them so you can roll back if needed.
