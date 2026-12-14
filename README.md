# favicon & PWA icon checklist

A short, opinionated checklist for the three files every small site forgets to ship. No build step, no dependencies.

## The checklist

1. `favicon.ico` contains 16, 32 and 48 px sizes — not a single PNG renamed.
2. `favicon.svg` exists for modern browsers; keep it square, no padding tricks.
3. `apple-touch-icon.png` is 180x180 and has **no transparency** (iOS renders black otherwise).
4. PWA icons: 192x192 and 512x512, plus one **maskable** 512 with ~20% safe padding.
5. `site.webmanifest` lists every icon path that actually exists (half the broken PWAs point at deleted files).
6. `theme_color` in the manifest matches the page background, or the splash screen flashes.
7. `og:image` is 1200x630 and readable at 300px wide.
8. Every icon referenced in HTML/manifest returns 200 — curl them.
9. Test the maskable icon at 48px: if the logo touches the edge, Android will clip it.
10. After deploy, hard-reload and check the tab at 16px. Blurry means the .ico is upscaled.

## Verify quickly

```sh
for u in /favicon.ico /favicon.svg /apple-touch-icon.png /site.webmanifest; do
  printf '%s -> ' "$u"; curl -s -o /dev/null -w '%{http_code}\n' "https://your.site$u"
done
```

## Why I wrote this

I ship small sites and kept redoing these assets by hand. I turned the last round into a kit: 18 files (ico, svg, apple-touch, three PWA icons, manifest, QA matrix, three social cards, a release checklist and an offline demo page).

If you would rather not redo it: [PNG Icon Lab — Launch Kit, $39 one-time](https://iangxun.gumroad.com/l/cdeeyr) (single-seat commercial license, no subscription).

Either way, take the checklist. It is free and it is the part that actually breaks.