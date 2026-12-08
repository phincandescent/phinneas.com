# Printer Ink Saver web pages

Public pages for [Printer Ink Saver](https://github.com/phincandescent/Printer-Ink-Saver), a small Windows
tray app that prints a tiny maintenance page on a schedule so a seldom-used inkjet printer's nozzles don't
dry out. GitHub Pages serves them at <https://phinneas.com/printer-ink-saver/>.

Last updated: December 7, 2026

## Why these pages exist

The app's optional Google Drive sync signs in through the app's own Google OAuth client. Google only lets a
consent screen be published (status **In production**, so sign-ins don't expire every 7 days) once its
**Branding** page lists an app home page, a privacy policy and terms of service on an authorized domain.
These pages are those three links, with `phinneas.com` as the authorized domain.

## Files

| File | Contents |
|---|---|
| `index.html` | Home page: what the app does, with links to the policy, terms and phinneas.com |
| `privacy.html` | Privacy policy: what the app reads and stores, what Drive sync uploads, the `drive.file` permission, and Google's Limited Use terms |
| `terms.html` | Terms of service |
| `style.css` | Shared styles matching the phinneas.com homepage (background images come from `../images`) |
| `README.md` | This file. Kept off the website by the repo's `_config.yml`. |

## Keep in mind

- **The URLs are on Google's Branding page.** Keep `/printer-ink-saver/`, `privacy.html` and `terms.html`
  where they are, or update the Branding page at the same time.
- **Keep the privacy policy in step with the app.** If the app changes what it syncs to Drive or which
  Google permissions it requests, update `privacy.html` and its "Last updated" date.
- **Search engines are asked not to index these pages.** Each page has
  `<meta name="robots" content="noindex, nofollow">`; add it to any new page. Don't block the folder in
  `robots.txt` instead: crawlers then can't see the tag, and a linked page can still show up as a bare URL.
- **Preview locally** from the repository root, then open <http://localhost:8765/printer-ink-saver/>:

  ```powershell
  python -m http.server 8765
  ```
