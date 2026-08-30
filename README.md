# Elie or Kieran? — Pixel Quiz

A no-build, multi-page quiz website with:

- Name entry before starting
- 15 separate question pages (`q1.html` to `q15.html`)
- Exactly two choices on every standard question: **Elie** and **Kieran**
- Alert revealing the correct answer after every click
- Automatic navigation to the next question
- Numeric final tie-break
- Sage green + pink pixel-art design
- CSS-drawn pixel characters: dark-haired bearded man + dark-haired woman
- Slightly different scene styling per question
- Shared live leaderboard through Supabase
- Local browser leaderboard fallback if Supabase is not configured

## 1. Change questions and answers

Open `config.js`.

Every question looks like:

```js
{
  "text": "Who is more likely to win a spontaneous dance-off?",
  "answer": "Elie",
  "scene": "arcade"
}
```

Change `"answer"` to either `"Elie"` or `"Kieran"`.

The 15 questions, their answers, the tie-break question, and the tie-break target are all in this single file.

## 2. Run it locally

Because these are plain HTML/CSS/JS files, you can open `index.html` directly.

For the most reliable browser behavior, serve the folder with a tiny local server:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## 3. Turn on the shared LIVE leaderboard

The site works without any database, but scores then only exist in that browser.

For a shared leaderboard:

1. Create a Supabase project.
2. Open Supabase SQL Editor.
3. Run `supabase-setup.sql`.
4. In Supabase, copy your project URL and **publishable/anon key**.
5. Put them into `config.js`:

```js
supabase: {
  url: "https://YOUR-PROJECT.supabase.co",
  anonKey: "YOUR_PUBLISHABLE_OR_ANON_KEY"
}
```

Never put a Supabase `service_role` key in front-end code.

The site listens for database changes and refreshes the leaderboard automatically.

## 4. Publish

Upload the whole folder to any static host, for example GitHub Pages, Netlify, Cloudflare Pages, or Vercel.

Make sure all HTML files plus `styles.css`, `config.js`, and `app.js` stay together in the same directory.

## Ranking

1. Higher score wins.
2. If scores tie, the closest numeric tie-break guess to `tiebreak.target` wins.
3. If those also tie, the earlier submitted score ranks first.

## Notes

The supplied questions are starter copy only. Replace them in `config.js` with your actual Elie/Kieran questions.
