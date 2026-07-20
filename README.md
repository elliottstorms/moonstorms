# Moon Storms

The landing page for [Moon Storms](https://elliottstorms.github.io/moonstorms/),
a small catalog of long-form sleep audio: brown noise, green noise, heavy
rainfall, deep space drone, and blizzard wind, twelve hours each.

Live at **https://elliottstorms.github.io/moonstorms/**

## What this repo is

One static page, no build step, no JavaScript, and no dependency but the web
font. It is served
straight off GitHub Pages from `main` with a `.nojekyll` marker so the files
ship exactly as written.

| File | What it is |
|---|---|
| `index.html` | The whole site. Markup, inline CSS, and copy in one file. |
| `pins/` | Pinterest pin images at 1000x1500, served at their own Pages URLs for Save-from-URL. |
| `.nojekyll` | Tells Pages to skip Jekyll and serve the files as-is. |

## Why it looks the way it does

The page has one job: explain what the audio is and get out of the way. Design
notes for anyone reading the CSS:

- **Everything inline.** At this size a build step and a stylesheet request cost
  more than they return. The page is under 4 KB of markup and renders in one
  round trip after the font.
- **Dark by default, with a warm accent.** Gold on near-black, purple used only
  for links and the wordmark. The palette is deliberately narrow: gold, purple,
  a warm off-white, and a muted grey in `:root`, over a near-black background.
- **The moon is CSS, not an image.** A gold circle with a radial-gradient mask
  punched out of it, so it stays sharp at any density and costs no request.
- **No motion beyond a single hover lift.** People arrive at a sleep-audio page
  from a phone, at night, often in bed. Nothing here should be attention-getting.

The type is Poppins for prose and JetBrains Mono for the eyebrow and wordmark,
the same pairing used across the rest of the MoonOps surfaces.

## Working on it

There is nothing to install.

```bash
git clone https://github.com/elliottstorms/moonstorms.git
cd moonstorms
python3 -m http.server 8000     # then open http://localhost:8000
```

Edit `index.html`, reload, done. Pushing to `main` publishes within a minute or
two.

## Use

The markup and CSS in `index.html` are free to copy. The Moon Storms name, the
copy, the audio catalog, and the pin artwork are brand assets and are not
licensed for reuse.

---

Built by [Elliott Storms](https://github.com/elliottstorms). Part of MoonOps.
