# MagicLink site

Public website for MagicLink, the smart link platform built and operated by Magic Music (Magic Records).

Static HTML and CSS. No build step, no JavaScript, no cookies, no third-party requests.

## Pages

| File | URL | Purpose |
|---|---|---|
| `index.html` | `/` | Product overview |
| `spotify.html` | `/spotify` | Spotify integration and data use statement |
| `about.html` | `/about` | The company behind the product |
| `contact.html` | `/contact` | Contact details |
| `privacy.html` | `/privacy` | Privacy Policy |
| `terms.html` | `/terms` | Terms of Use |
| `404.html` | | Not-found page |

The header and footer are repeated in every page. When you change one, change all seven.

## Preview locally

```
python -m http.server 4173
```

Then open http://localhost:4173. Links are relative and extensionless so the site works at a domain root (Vercel) and under a sub-path (GitHub Pages). Locally, open inner pages with the `.html` suffix (`/spotify.html`).

## Deploy

Import the repo in Vercel as a static project (no framework, no build command, output directory `.`). `vercel.json` sets clean URLs and security headers. Attach the production domain afterwards.

## Before this goes live

Everything on the site must stay true. Confirm each of these first:

- [ ] Audience figures on `/` and `/about` (17M+ playlist followers, 159 playlists, 20M+ YouTube, 700K+ Instagram) are current.
- [ ] "Magic Records", the Lynnwood address and `hello@magicrecords.io` match the registered business details used in the application.
- [ ] `privacy.html` sections 3, 5 and 8 match what the release pages do in production (consent sheet, Meta Pixel and Conversions API settings, retention).
- [ ] `spotify.html` matches the scopes and endpoints the Spotify app actually uses.
- [ ] The privacy policy and terms have had a legal read.
- [ ] Release pages link to `/privacy`.

## Brand rules

- Do not use the Spotify logo, Spotify green as a brand colour, or wording such as "powered by Spotify".
- Do not put "Spotify" in the product name.
- Keep the non-affiliation line in the footer.

## Live address

The site is served at **https://link.magicrecords.io** (the smartlink domain). Three host-scoped rewrites in the dashboard repo's `server/vercel.json` proxy `/`, the page names and `/assets/*` to this repo's GitHub Pages build, so a push to `main` here updates the live site within a few minutes. A new page needs its name added to that rewrite and to the reserved smartlink slugs (`server/src/lib/smartlink/slug.js`).
