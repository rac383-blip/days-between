# Days Between

A small, draggable widget that counts the days between two dates.

## Features

- **Flexible date entry:** `12/25/2026`, `2026-12-25`, `Dec 25`, `25th of December 2026`, `20261225`, `today`, `t+30`, `yesterday`, `tomorrow`
- **T button** fills a box with today's date; **Esc** clears a box
- **Click the number** to cycle between days, weeks, months and years
- **+1** counts both the start and the end day (inclusive)
- A breakdown line shows, for example, `10 wk 3 d · 2 mo 12 d`
- **Copy** button puts the number on your clipboard
- Drag it by the grip bar (or use the arrow keys), and minimize it to a small tab
- Light and dark mode follow your system setting
- Your dates and the widget's position are saved in the browser (`localStorage`)

## Use it

It's one self-contained file. Open `index.html` in any modern browser, or host it with GitHub Pages:

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**, choose **Deploy from a branch**, then pick `main` and `/ (root)`.
3. The widget will be live at `https://<your-username>.github.io/<repo-name>/`.

## Notes

The "float on top", opacity and window-pinning controls only appear when the widget runs as an installed desktop app from Claude. In a normal browser they stay hidden, and everything else works the same.

The page loads the Inter font from Google Fonts. Offline, it falls back to your system font.
