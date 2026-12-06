# Pick Me Behaviour

A desi party trivia game for the big screen. Teams take turns picking tiles on a board. Each tile hides a question, and every correct answer uncovers a piece of a secret picture. Guess the picture before the other teams do to win big.

I built it for a Diwali game night with about 20 friends, and it was a huge hit.

![A question on the game board](screenshot.png)

**▶ Play the demo:** open `index.html` in Chrome or Safari, or use the GitHub Pages link in this repo's About section.

## How it plays

- **Teams pick tiles.** Each tile is named after a sweet, a street food or a city, and hides a question. Answer it and the tile flips to show part of the hidden picture.
- **Guess the picture.** Any team can guess the full picture at any time for bonus points.
- **Surprise tiles:**
  - 🔒 **Locked tiles** only open after a few others have been answered.
  - 💣 **Bomb tiles** cost points.
  - 🧧 **Shagun tiles** reveal a bonus after someone answers them.
- **Bhaiya, Kitne Ka?** A bonus price-guessing round (think Costcodle) for Indian products. Open it any time with the **Kitne Ka?** button.
- **Leaderboard, fireworks and a final podium** to finish the night.

## Hosting a game night

1. **Make it yours (privately).** Open **🔒 Host setup** before you share your screen. It's where you change the questions, answers, points, the hidden pictures and the welcome and closing messages. Questions and answers can include photos, GIFs, audio or video clips.
2. **Show the TV-friendly page.** The **Teams** page only has team names, so it's safe to show to guests.
3. **Save it as one file.** **⬇ Download everything** saves the game, with all your questions and media, as a single `.html` file. Open that file on any laptop to play, even offline.

## Under the hood

- **One self-contained HTML file.** It uses plain JavaScript with no framework, no build step and no server.
- **Fonts are bundled inside the file** so it looks the same offline.
- **Your data stays local.** Questions and settings are saved in the browser with localStorage, and pictures and clips with IndexedDB.
- **Sounds are generated in the browser** with the Web Audio API, so there are no audio files to load.

The demo ships with two original illustrations and a set of sample questions. Swap in your own through Host setup.
