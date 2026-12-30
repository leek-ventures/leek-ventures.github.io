# leek-ventures
Leek Ventures LLC company website, published at https://leek-ventures.github.io/ from `main`.

- `index.html` lists all the games. Each game is one tile in the wall and one `<section>`; `/#starputt` and so on open straight at a game.
- `site.css` holds each game's colours and lettering.
- `art/` has a tile and a gameplay picture for each game, and the picture shown when the link is shared.
- Keep `app-ads.txt` and `googledb71fd5b2e5ee669.html` where they are: AdMob and Google Search Console check them.
- `monkey/wheel.json` is Monkey Game's Banana Wheel switch, read by the game at start (from 1.0.7). `"gemSpins": false` turns spins paid with gems off for everyone; `"gemSpinsOff": ["KR", "KOR"]` turns them off in more countries (give both the two-letter and the three-letter country code, since the App Store reports three letters and Google Play two; Belgium, Brazil and China are always off in the game itself). Free and ad spins stay on. Keep it valid JSON: a broken file is ignored and the game keeps the last good copy it saw.
