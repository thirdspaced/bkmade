# AIM Planet (bkmade.nyc) v0.2

## Where things live
- `content/diary.txt`  the journal. Plain text. This is the file you will edit most.
- `content/videos.txt` the video menu. One line per video.
- `img/`               pictures for diary entries
- `v/`                 video files
- `index.html`         the site itself (layout, colors, robot replies)
- `brooklyn-bound/`     the subway car page, at bkmade.nyc/brooklyn-bound. Ads are the `ADS` list in its script.
- `wish-book/`          The Big Wish Book, the flip-through toy catalog, at bkmade.nyc/wish-book. The toy list is `SECTIONS` at the top of its script. The last four sections (Viral on TikTok, For Teens, For Grown-Ups, Clothes for Everybody) carry a `spotted` date for their page footer, and their items carry a `url` that adds the maker's shop as a button on the order form. Adding or removing a page means updating `ORDER_PAGE` and the contents list in `buildIntro`. Cover photos are `wish-book/img/fam1.jpg` to `fam6.jpg`. Product photos are in `wish-book/img/toys/` (one JPEG per slot, from the maker's website or the store that sells it, listed in `PHOTOS` in the script). If `wish-book/photos.json` exists, its live Amazon photos and product links take over; the "Wish Book toy photos" action rebuilds it twice a day using `wish-book/asins.json` (one line per toy slot) once the Amazon secrets are set.
- `hair-routine-builder/` the hair routine quiz, at bkmade.nyc/hair-routine-builder. Linked from the top menu only, not in the diary. Products and prices are the list near the top of its script, product photos are in `hair-routine-builder/img/`, and `AMAZON_TAG` in the script is where an Amazon Associates tag goes.
- `escape/index.html`  Escape, the fire escape window, at bkmade.nyc/escape. The list of things the pigeon brings back and her timing are at the top of its script.

## Add a diary entry (no graphics needed)
1. On GitHub, open `content/diary.txt` and click the pencil.
2. Paste this at the top, under the notes, and change the words:

```
---
title: my new entry
date: 12 Nov 2026 | 9:00 pm
mood: sleepy
tags: ramble

Write whatever here. A blank line starts a new paragraph.
```

3. Commit. The site updates in about a minute.

With no `image:` line the page builds a title card for the entry by itself.
To use a picture, upload it to `img/` and add `image: img/yourfile.png`.
Every optional line (sticker, note, stamp, receipt, scratch, video) is explained at the top of `diary.txt`.

## Add a video
Upload the .mp4 to `v/`, then add a line to `content/videos.txt`:  `My Title | v/myfile.mp4`

## Other edits (in index.html)
- Intro text and bio: search for `class="hello"`.
- Robot replies: the `RULES` list in the script. Set `CONTACT` to hand out an email or link.
- Colors and fonts: the `:root` block at the top of the stylesheet.
- The floating star is decoration only right now. It is the `#star` element, ready for your game.

## Put it on GitHub Pages
1. Create a repo and push these files to the `main` branch (keep `CNAME` and `.nojekyll`).
2. Repo Settings > Pages > Source: "Deploy from a branch", branch `main`, folder `/ (root)`.
3. Custom domain: `bkmade.nyc`. Tick "Enforce HTTPS" once the certificate is ready.
4. GoDaddy DNS for bkmade.nyc:
   - A records for `@`: 185.199.108.153, 185.199.109.153, 185.199.110.153, 185.199.111.153
   - CNAME for `www`: `<your-github-username>.github.io`

Pages from a private repo needs a paid GitHub plan (Pro or above). The repo stays private, the site itself is public.

## Preview on your computer
The diary loads from a text file, so double-clicking index.html will not show entries. Run `python3 -m http.server` in this folder and open http://localhost:8000.

`loops.py` is the Blender script that rendered the four videos.
