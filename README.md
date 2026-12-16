# YAW MUZIQ — website export

This is a static export of the YAW MUZIQ site, ready to host on GitHub Pages or any
static web host. It is a single self-contained `index.html` plus one `audio/` folder.

## What changed from the Claude artifact version

The live Claude artifact stores song files and download handling through Claude's own
platform. Neither of those work outside claude.ai, so this export was adjusted:

- The 12 song files (both EPs) are now real files in `audio/`, and `index.html` links
  to them directly instead of to Claude's internal file storage.
- The download buttons now use a plain browser download link instead of Claude's
  download feature. Downloads will work for every visitor once this is hosted.
- Everything else — the player, catalog, journal, events, forms — is unchanged. It's
  plain HTML/CSS/JavaScript with no build step and no external dependencies other than
  two Google Fonts loaded from Google's CDN.

## Publish it on GitHub Pages

1. Create a new GitHub repository (public, so Pages can serve it for free).
2. Upload `index.html` and the `audio/` folder to the repository root — drag-and-drop
   on github.com works, or:
   ```
   git init
   git add .
   git commit -m "YAW MUZIQ site"
   git branch -M main
   git remote add origin <your-repo-url>
   git push -u origin main
   ```
3. In the repo, go to **Settings → Pages**, set **Source** to the `main` branch and
   the `/ (root)` folder, then save.
4. GitHub gives you a URL like `https://<your-username>.github.io/<repo-name>/`
   within a minute or two.

## Notes

- Visitor likes, saved items, account details and the comment demo are stored in each
  visitor's own browser (`localStorage`), not on a server. They won't sync between
  devices or visitors, same as the current Claude artifact.
- The newsletter and contact forms are front-end only; they don't send anywhere yet.
  Wiring them up (for example to Formspree, a Google Form, or your own backend) is a
  separate step if you want real submissions.
- Audio is 128 kbps AAC in `.m4a` files, about 33 MB total — the same files as the
  current site, not your original studio masters.
