# faros.sh

The landing page for [Faros](https://github.com/faros-dev/faros), served by
GitHub Pages from the root of `main`. The app itself is at
https://app.faros.sh.

It is one static file, `index.html`, with its styles inline and no build
step. `assets/` holds the favicon and the two fonts the app also uses
(Archivo and Commit Mono, both under the SIL Open Font License). Type and the
teal accent follow `ui/src/styles.css` in the faros repository; the page's
neutral surfaces are its own.

To preview, open `index.html` in a browser, or run
`python3 -m http.server` in this directory.
