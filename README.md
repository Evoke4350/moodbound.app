# moodbound.app

Marketing site for [Moodbound](https://github.com/Evoke4350/moodbound-free), hosted on GitHub Pages.

Plain static HTML + one CSS file. No build step, no JS, no tracking.

## Files

- `index.html` — landing page
- `privacy.html` — privacy policy
- `styles.css` — all styles
- `icon.png` — app icon, also used as favicon and social image
- `.nojekyll` — disables GitHub's Jekyll processing

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy

Push to `main`. In repo settings, enable GitHub Pages from the `main` branch, root folder. Point the custom domain at `moodbound.app` if using one.
