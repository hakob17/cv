# Hakob Hakobyan — CV

Personal CV site, served with GitHub Pages: **https://hakob17.github.io/cv/**

Static HTML/CSS/JS — no build step, no dependencies.

## Design

An "optical bench" theme drawn from my doctoral work in laser physics:

- **fig. 1** in the hero is the result from my publication *Total Transparency in
  Tunneling of Counter-Propagating Waves* — one wave fully transmitted, its
  counter-propagating pair fully reflected.
- The accent color is 532 nm laser green; the counterpart red is He-Ne 632.8 nm.
- Type: [Spectral](https://fonts.google.com/specimen/Spectral) +
  [Fragment Mono](https://fonts.google.com/specimen/Fragment+Mono).

## PDF

[`Hakob_Hakobyan_CV.pdf`](Hakob_Hakobyan_CV.pdf) is generated from
[`cv-print.html`](cv-print.html) (a light, A4 print counterpart to the site):

```sh
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
  --headless=new --no-pdf-header-footer --virtual-time-budget=15000 \
  --print-to-pdf="Hakob_Hakobyan_CV.pdf" "file://$PWD/cv-print.html"
```

## Local preview

```sh
python3 -m http.server 4173
# open http://localhost:4173
```

## Deploy

Pushing to `main` updates the site (GitHub Pages, branch `main`, root folder).
