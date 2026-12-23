# Courtney Mamuscia — portfolio

Personal site for Courtney Mamuscia, fractional CMO and growth architect. One static page. No build step. The live site is on Cloudflare Pages at [courtney-mamuscia-portfolio.pages.dev](https://courtney-mamuscia-portfolio.pages.dev/).

The December 2026 refresh adds AI-native marketing, a 2026 deliverables gallery, the Henrich Advisory timeline, the RGB Spectrum rebrand, and the Inertia Systems to Blade AI migration. Roles, dates, and metrics come from her AEC resume, the earlier site, and public pages. The site says **20+ years** of experience. Do not shorten that to "10+" or drop the plus.

The work section opens with the Inertia Systems to Blade AI case. The case leads with screenshots from the Lovable website preview captured December 23, 2026, then Courtney's original homepage from Drive, the brand book, the banner, and the Groundbreak booth poster. Keep the original homepage in the case. Do not swap it for the later redesign on the live Inertia site. Brand-book pages come from Blade AI Brand Guidelines and Standards V1.0, August 2026.

Do not add a street address, a phone number, or reference contacts. Public contact is email and LinkedIn only.

- Email: [courtneyjaret@mac.com](mailto:courtneyjaret@mac.com)
- LinkedIn: [linkedin.com/in/courtneymamuscia](https://www.linkedin.com/in/courtneymamuscia/)
- Location line: Denver, CO / Remote

## Preview locally

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 4173
```

Then visit `http://localhost:4173/`.

## Publish

Cloudflare Pages deploys this repository. There is no build command. The site root is the repository root. `.nojekyll` stays in place so every file is served as-is.

Canonical and Open Graph URLs in `index.html` point at `https://courtney-mamuscia-portfolio.pages.dev/`. If a custom domain is added later, update:

- `<link rel="canonical">`
- `og:url`, `og:image`, `twitter:image`
- the `url` and `image` fields in the JSON-LD block

## Palette and type

Creative Disruptor, on a warm paper ground. Most surfaces are cream, white, and black. Red is the accent (marks, the ribbon dots, buttons, the portrait blob). Yellow is reserved for dark surfaces, the crossing-grid square, circular arrow buttons, and a few highlights. Yellow is not used as small text on cream or white.

| Token | Hex |
| --- | --- |
| Black | `#101010` |
| Vivid Red | `#E63946` |
| Yellow | `#F4C542` |
| Light Gray | `#EAEAEA` |
| White | `#FFFFFF` |
| Cream (page ground) | `#F6F1E7` |

Type is self-hosted (SIL Open Font License): Plus Jakarta Sans for headings and the cover, Fraunces italic for the short accent lines, Outfit for body text. License texts are in `assets/fonts/`. Syne files are still in that folder from the first version and are not used on the page.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The page |
| `styles.css` | Layout and palette |
| `script.js` | Footer year, sticky header, mobile menu, scroll reveal |
| `emme.js` | Scripted Emme chat. No API key. Loads answers from `emme-responses.json`. |
| `emme-responses.json` | Editable Emme response database: topic ids, trigger phrases, and answer text. |
| `assets/emme-avatar.jpg` | Square photo Courtney sent for Emme's chat avatar |
| `404.html` | GitHub Pages missing-page screen |
| `favicon.svg` | Tab icon |
| `assets/courtney-mamuscia.webp` | Hero portrait, WebP, 800px wide |
| `assets/courtney-mamuscia.jpg` | JPEG fallback of the same portrait |
| `assets/og.jpg` | Social share image, 1200×630 |
| `assets/apple-touch-icon.png` | Home-screen icon |

## 2026 gallery

The `#year-2026` section is a card grid. To add a carousel, flyer, speaker one-pager, or booth photo, copy a `.deliverable-card` and point the image at a file in `assets/work/`. Use a `.graphic` block when there is no real image yet.

Public screenshots and case visuals currently in `assets/work/`:

- `blade-lovable/` — selected screenshots from the Blade AI Lovable website preview
- `blade-original/` — Courtney's original Blade AI homepage
- `brand-book/` — Blade AI brand guidelines pages
- `blade-ai/` — Blade AI by Inertia banner and Groundbreak booth poster
- `rgb-spectrum-home.jpg` — current rgb.com homepage for the RGB rebrand
- `henrich-advisory-home.jpg` — Henrich Advisory homepage
- `clients/` — Drawer AI, Ascent / Dr. Julie, Dr. Rick Perea (both speaker one-pager pages and the media one-pager), Hot Flash Health, MBCA, and Hello Hilltop pieces
- `drawer-ai-home.jpg`, `drawer-case-studies.jpg`, `drawer-starr-case-study.jpg`
- `qnect-early-connected-models.jpg`
- `ascent-health-center.jpg`, `dr-rick-perea.jpg`

Do not replace the original Blade AI homepage with screenshots of the later live redesign. The Lovable preview screenshots sit alongside that original homepage.

The preview includes Emme, a scripted chat. She is Courtney's daughter and answers visitor questions about Courtney from the portfolio only, including paraphrases and conversational questions. Her answers live in `emme-responses.json`, so the wording and trigger phrases can be updated without rewriting the chat logic. If she does not know, she says so and points to Courtney's email and LinkedIn. Do not add an API key for this chat. Her chat button and header use the square photo Courtney sent, `assets/emme-avatar.jpg`. Do not generate or retouch that likeness.

Do not publish a client logo, unpublished case study, or quotation without permission. Do not invent metrics.

## What not to invent

Clients, metrics, quotations, and testimonials that are not already in the resumes or in Courtney's notes. The resumes are the source for numbers. The notes are the source for how the offer is described.
