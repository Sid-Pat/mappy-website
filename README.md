# Mappy website

Download page and setup guide. Live at https://mappy-app.pages.dev (Cloudflare Pages).

Deploy (Node 22, wrangler v3, same as SRP Labs sites):

    mkdir -p /tmp/mappy-dist && cp -R index.html logo.svg og.jpg fonts /tmp/mappy-dist/
    npx wrangler@3 pages deploy /tmp/mappy-dist --project-name mappy-app --branch main

On a new app release, update the download link and version number in `index.html`.
