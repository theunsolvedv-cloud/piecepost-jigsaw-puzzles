# Piecepost: Jigsaw Puzzles — Netlify and Git handover

Package: `com.jigsawpuzzles.piecepost`
Proposed Netlify site: `https://piecepost-jigsaw-puzzles.netlify.app` (availability not confirmed).
Publisher: Stralen Digital LLC; support: stralendigital@gmail.com.

The repository contains a dependency-free static website in `public/`, including all six legal/support pages mirrored from the Mahjong site's navigation, plus a landing page. Editable Markdown is in `content/`. If editing Markdown, update its corresponding HTML in `public/<slug>/index.html` too.

## Create a private Git repository
Run this **inside this app's folder**, not the Android source folder:
```sh
git init -b main
git add .
git commit -m "Add game website and privacy pages"
git remote add origin <YOUR_NEW_REPOSITORY_URL>
git push -u origin main
```
Create the empty Git repository first. Never put the game keystore, passwords, Firebase configuration, API keys or Android source in this public website package.

## Netlify
- Add new project → Import existing repository. Choose this app's separate repository and main branch.
- Build command: leave blank. Publish directory: `public` (already in netlify.toml). No environment variables required.
- Alternatively, drag `public/` onto Netlify Drop for manual deploy.
- Set site name to `piecepost-jigsaw-puzzles` if available. Use the actual final hostname if not.
- Verify the live URLs before adding them to game settings or Play Console:

| Purpose | Proposed URL |
|---|---|
| Developer website | https://piecepost-jigsaw-puzzles.netlify.app/ |
| Privacy policy | https://piecepost-jigsaw-puzzles.netlify.app/privacy-policy |
| Data deletion link | https://piecepost-jigsaw-puzzles.netlify.app/data-deletion |
| Trader information | https://piecepost-jigsaw-puzzles.netlify.app/trader-status |
| Developer | https://piecepost-jigsaw-puzzles.netlify.app/developer |
| Support | https://piecepost-jigsaw-puzzles.netlify.app/support |
| Terms | https://piecepost-jigsaw-puzzles.netlify.app/terms-of-use |
| Advertising seller record | https://piecepost-jigsaw-puzzles.netlify.app/app-ads.txt |

Add the developer website and privacy URL in Google Play; data deletion URL where the form requests it. Verify the AdMob account's exact app-ads.txt snippet (publisher ID follows the supplied production ad IDs) and confirm the crawler finds the plaintext file. The Play link becomes useful once listing availability is established.

## Release checks
The legal text reflects the intended build (local-only puzzles, AdMob/UMP, optional analytics and Crashlytics, local reminders). Before publishing, confirm final source, actual SDK configuration, audience, data retention and legal publisher details. Match in-game policy and opt-out paths exactly. Explicit opt-outs must persist; required regional consent must be respected. Do not claim the site is deployed or approved by Google until verified. The documents are review-ready drafts for the developer, not legal advice.
