# Moodbound — marketing site

Source for [moodbound.app](https://moodbound.app), the landing page for the [Moodbound](https://github.com/Evoke4350/moodbound-free) iOS app.

Moodbound is a free, open source mood tracker built for bipolar disorder. It reads Apple Health data and uses Bayesian models to detect pattern shifts you might miss. On-device, no accounts, no tracking. [Free on the App Store.](https://apps.apple.com/us/app/moodbound/id6752506815)

## About this repo

Plain static HTML and one stylesheet. No build step. No JavaScript. No analytics. Hosted on GitHub Pages with a custom domain via Porkbun DNS.

## Files

| File           | Purpose                                           |
|----------------|---------------------------------------------------|
| `index.html`   | Landing page                                      |
| `privacy.html` | Privacy policy                                    |
| `styles.css`   | All styles (Fraunces + Newsreader, light/dark)    |
| `icon.png`     | App icon. Used as favicon and OpenGraph image     |
| `CNAME`        | Points GitHub Pages at `moodbound.app`            |
| `robots.txt`   | Allows all crawlers, points to sitemap            |
| `sitemap.xml`  | Lists the two pages                               |
| `.nojekyll`    | Disables GitHub's Jekyll processing               |

## Local preview

```sh
python3 -m http.server 8000
# open http://localhost:8000
```

## Design notes

Editorial-botanical direction. Serif typography (Fraunces display, Newsreader body) served via [fonts.bunny.net](https://fonts.bunny.net), a privacy-respecting Google Fonts mirror. Paper-and-ink palette pulled from the app icon. Respects `prefers-reduced-motion` and `prefers-color-scheme`. Skip link, focus rings, semantic landmarks.

## License

MIT. Same as the app.
