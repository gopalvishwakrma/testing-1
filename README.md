# OwnersLane static website

The production-ready static site is in `public/`. It has no build step: publish the **contents** of that directory as the web root so `index.html` is served at `/`.

## Files

- `public/index.html`: page, styles, and client-side behavior
- `public/assets/images/`: content-hashed image assets
- `public/assets/icons/`: favicon and app icons
- `public/assets/media/`: content-hashed intro video
- `public/site.webmanifest`: web app metadata
- `public/robots.txt` and `public/sitemap.xml`: crawler discovery

Keep directory names, filenames, and letter case unchanged. The page expects `assets/` paths relative to `index.html` and is configured for the canonical origin `https://www.ownerslane.com/`.

## Production server settings

- Serve the site over HTTPS and redirect alternate hostnames to `https://www.ownerslane.com/` to match the canonical URL.
- Enable Brotli or gzip compression for HTML, CSS, JavaScript, JSON, and XML responses.
- Serve `.mp4` as `video/mp4`, `.webp` as `image/webp`, and `.webmanifest` as `application/manifest+json` (or `application/json`).
- Revalidate `index.html` and `site.webmanifest` on each visit. Hash-named files in `assets/images/` and `assets/media/` can use `Cache-Control: public, max-age=31536000, immutable`.
- The page uses Google Fonts and Google Tag Manager; those remain external runtime dependencies.

## Release package

`ownerslane-production-2026-12-11.zip` contains the contents of `public/` at the archive root. Extract that package into `/var/www/ownerslane_web/public/` on this Nginx setup. Keep `archive/`, `deployment/`, and this README outside the document root.


## Nginx deployment

A site configuration template is provided at `deployment/nginx/ownerslane.com.conf`. It expects the project directory at `/var/www/ownerslane_web` and serves `/var/www/ownerslane_web/public` as the document root, serves the hash-named image and video files with long immutable caching, sets HTML and crawler metadata to revalidate, enables gzip for text responses, and retains the configured security-header snippet.

Review the certificate paths and confirm `/etc/nginx/snippets/security-headers.conf` exists on the server before installing it. The configuration is a local template; it has not been copied to the server or activated. Run `sudo nginx -t` on the server before reloading Nginx.
