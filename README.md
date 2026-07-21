# Anime Rec Counter

A shareable, zero-install anime recommendation page. Your friends open a link, type a mood ("dark and emotional") or a title, or tap genre filters — and get ranked picks pulled from your personally rated list.

No app to install, no sign-up, no server to wait on. Just a webpage.

## How it works

- **`anime_log.csv`** — your master list. Every anime, its genres, and your rating (1–10). This is the only file you normally edit, and you can open/edit it in Excel.
- **`build_data.py`** — a small pandas script that converts the CSV into `anime-data.js`, the format the webpage reads.
- **`index.html` / `script.js`** — the actual page. Matches searches/filters against genres, weights results by your rating, and shows the top 8 as ticket cards.

## Updating your list

1. Add/edit rows in `anime_log.csv` (Excel or any text editor works)
2. Regenerate the data file:
   ```bash
   python build_data.py
   ```
3. Commit and push — the live site updates automatically:
   ```bash
   git add .
   git commit -m "Update anime list"
   git push
   ```

## Deploying so you can send a link

1. Create a new repo on GitHub (e.g. `anime-recs`)
2. Push this folder to it:
   ```bash
   git init
   git add .
   git commit -m "Initial anime rec counter"
   git branch -M main
   git remote add origin https://github.com/<your-username>/anime-recs.git
   git push -u origin main
   ```
3. On GitHub: go to **Settings → Pages**
4. Under "Source", pick the `main` branch and `/ (root)` folder, then **Save**
5. GitHub gives you a link like:
   ```
   https://<your-username>.github.io/anime-recs/
   ```
6. Send that link to anyone — it opens instantly in any browser, phone or laptop, no installs.

Pages usually takes 1–2 minutes to go live after your first push.

## How search works

- **Genre chips**: tap one or more — results must match at least one.
- **Free text**: matches titles/genres/notes directly, and also understands a few mood words (e.g. "dark," "wholesome," "funny," "scifi") mapped to genres in `script.js` under `MOOD_MAP` — add your own words there if you want it to understand more.
- **Your rating** always factors in as a tiebreaker, so between two equally matching shows, the one you rated higher surfaces first.

## Extending it later

- Add more mood keywords to `MOOD_MAP` in `script.js`
- Add a "similar to ___" feature that finds anime with overlapping genres to a title someone picks
- Swap the static list for the Jikan API to auto-fill genres for new entries
- Add posters/cover images per anime (store an image URL column in the CSV)

## Project structure

```
anime-recs/
├── anime_log.csv     # your master list — edit this
├── build_data.py     # CSV -> anime-data.js converter
├── anime-data.js      # generated, don't edit by hand
├── index.html         # page structure + styling
├── script.js          # search/filter/scoring logic
└── README.md
```
