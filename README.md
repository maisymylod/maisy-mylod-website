# maisy-mylod-website

Personal site. Static files, no build step, hosted on GitHub Pages from `main`.

```
$ ls
index.html  experience.html  projects.html  contact.html (redirect)
theme.css   styles.css       stage.css       script.js    assets/
```

`theme.css` holds design tokens, `styles.css` holds shared components, `stage.css` is
the stage-lit layer (dark re-tune for every page, plus the home page), and `script.js`
is a single IIFE exposing no globals. See [DESIGN_NOTES.md](DESIGN_NOTES.md).

## Run it

```
python3 -m http.server 8765
open http://127.0.0.1:8765/
```

## House rule

Every engineering number on the site comes from a held-out eval or benchmark committed
in the repository it names. If a figure cannot be reproduced, it is labelled pending.
