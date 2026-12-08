# faros.sh

The landing page for [Faros](https://github.com/faros-dev/faros), served by
Cloudflare as a static-assets Worker. The app itself is at
https://app.faros.sh.

The site is one static file, `public/index.html`, with its styles inline and
no build step. `public/assets/` holds the favicon and the two fonts the app
also uses (Archivo and Commit Mono, both under the SIL Open Font License).
Type and the teal accent follow `ui/src/styles.css` in the faros repository;
the page's neutral surfaces are its own.

## Preview

    npx wrangler dev

or open `public/index.html` in a browser.

## Deploy

    npx wrangler deploy

This uploads `public/` and attaches the `faros.sh` custom domain, as set in
`wrangler.jsonc`. The first run asks you to log in to Cloudflare.
