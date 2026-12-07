# Flame Wars news feed

The game's title-screen GAME UPDATE FEED reads `news.json` from this repo's GitHub Pages site.

- `news.json`: `{"posts": [...]}`. Each post has `id`, `date` (YYYY-MM-DD), `kind` (news, update, relic_drop, daily_edition or event), `title`, `body` (short plain text), and optionally `image` (an https URL, usually `images/<file>.png` on this site), `link_screen`, `link_data` and `pinned`.
- `images/`: post images (PNG, JPEG or WebP, long side up to 1024 px).

The game merges these posts with the ones bundled in each build, matching them by `id`, and the live copy wins. Posts are drafted as features ship and published only after approval.
