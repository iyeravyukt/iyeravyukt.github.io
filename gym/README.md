# PPL workout tracker (`/gym/`)

A phone-first push/pull/legs workout log. Live at https://avyuktiyer.com/gym/ once this folder is on `main`.

- **Install:** open the page in Safari → Share → Add to Home Screen. After the first visit it works offline (`sw.js` caches the app; form-video thumbnails are cached once viewed, videos themselves need a connection).
- **Data:** logs and plan edits are stored in this browser's `localStorage` on the device. Use *Copy backup* / *Restore from backup* (under Rules) to move them between devices or to the Claude version.
- **Coach:** the AI coach needs a Claude account, so it runs only in the Claude-hosted copy of this same page. Here the Coach button links there.
- **Form videos:** `VID` in `index.html` maps each exercise to a YouTube video found by web search (title noted beside each ID). Exercises the coach adds later get a YouTube search link instead.
- **Progress:** "See progress" on an exercise charts its best estimated 1-rep max per session (Epley formula: weight × (1 + reps/30), calculated from logged sets). Finishing every set shows total volume (weight × reps) and any new bests.
- **Weekly sets per muscle:** calculated from the current plan with a hand-made exercise→muscle map (`MUS`); main muscle counts 1 set, secondary 0.5. The coach sees these numbers too.
- **Not indexed:** the page sets `noindex`; it isn't linked from the homepage.

Files: `index.html` (the whole app), `sw.js` (offline cache), `manifest.webmanifest` + icons (home-screen install).
