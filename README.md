# CipherBionics

Marketing site for **CipherBionics** — functional, EMG-controlled bionic hands under $2,000.

> Enhance. Restore. Advance.

## What this is

A single-page static site (no build step). Just HTML, CSS, and assets.

```
index.html              # the entire site (HTML + CSS + JS inline)
assets/
  logo_mark.png         # CB emblem (nav / footer / favicon source)
  favicon.png
  founder_bsides.jpg    # founder photo
  hexdigit.mp4          # HexDigit demo video
  hexdigit_poster.jpg   # video poster frame
```

## Run locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy

Hosted on **Cloudflare Pages**, connected to this repo.

- Framework preset: **None**
- Build command: *(none)*
- Build output directory: `/`

Every push to `main` auto-deploys to https://cipherbionics.com
