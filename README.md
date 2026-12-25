# World Clock — Landing Page

Web presence for the **"World Clock"** Zepp OS watch face (Amazfit): a dual time zone
watch face launching soon on the Amazfit Store at **$1.99**.

## What this is

A polished, self-contained single-page marketing site (`index.html`) — inline CSS,
system font stack, no external JS frameworks, dark theme matched to the watch face
(near-black `#0b0e14`, orange `#ff7a00`, green `#2fd06b`). Mobile-responsive.

Sections:

- **Hero** — headline, subhead, CTA "Get it on the Amazfit Store"
- **Showcase** — round face (large), square + AOD + settings (grid), full-width overview strip
- **Features** — 6 cards: dual zones w/ dates, day/night progress bars, "work together" dot, luminous seconds orbiter, battery + heart-rate gauges, 56-city automatic DST (UTC −11:00…+14:00)
- **Pricing** — today $1.99 · 2 zones; coming: Trio $2.99, Quad $3.99
- **FAQ** — no phone needed · 17 Amazfit models (incl. T-Rex 3, Balance 3, GTR 4, Bip 5) · automatic DST
- **Footer**

Basic SEO included: `<title>`, meta description, Open Graph tags (`og:image` = `assets/mockup_face.png`), semantic headings.

Images live in `assets/` (copies of the originals in `../world-clock/docs/` and
`../world-clock/store-kit/` — originals untouched).

## Live URL (GitHub Pages)

**https://su1-hue.github.io/world-clock-landing/**

Repo: https://github.com/su1-hue/world-clock-landing (public, branch `main`, Pages enabled).
To update the site: edit files here, `git add -A && git commit && git push` — Pages picks it up within ~1 minute.

## Domain shortlist (checked 2026-12-25 via RDAP)

| Candidate | Status | Approx. cost | Notes |
|---|---|---|---|
| **worldclockface.com** | ✅ AVAILABLE | ~$10/yr | Best fit — literally describes the product; 16 chars, pronounceable |
| **tzclock.com** | ✅ AVAILABLE | ~$10/yr | Shortest (9 chars), punchy, techy |
| **wearworldclock.com** | ✅ AVAILABLE | ~$10/yr | Action-oriented, wearable angle; 16 chars |
| **dualzone.watch** | ✅ AVAILABLE | ~$25–35/yr | Very on-brand TLD, but pricier |
| **worldclock.store** | ✅ AVAILABLE | ~$10–15/yr | Commerce-flavoured alternative |
| getworldclock.com | ❌ taken | — | Registered 2026-05 (Cloudflare) |
| worldclockapp.com | ❌ taken | — | Registered since 2020 |
| dualtimezone.com | ❌ taken | — | Registered 2024 (GoDaddy) |

**Recommendation:** buy **worldclockface.com** (~$10/yr) as the primary domain.
Fallbacks in order: `tzclock.com`, `wearworldclock.com`.
(`dualzone.watch` is a nice secondary if budget allows — ~$25–35/yr.)

Availability was verified via Verisign RDAP (`.com`) and Identity Digital RDAP
(`.watch`, `.store`); re-verify at purchase time — domains can be sniped.

## Next steps for the owner

1. **Buy the chosen domain (~$10)** at any registrar (Namecheap, Porkbun, Cloudflare,
   GoDaddy…). Example: `worldclockface.com`.
2. **Point the domain at GitHub Pages.** GitHub Pages supports custom domains two ways:
   - **CNAME (recommended):** at the registrar, add a CNAME record
     `www → su1-hue.github.io.` (note the trailing dot). Then in the GitHub repo:
     **Settings → Pages → Custom domain** → enter `www.worldclockface.com` and tick
     **Enforce HTTPS**.
   - **Apex (bare domain):** add an A record for `worldclockface.com` pointing to
     GitHub's Pages IPs `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
     `185.199.111.153` (all four), set the custom domain to `worldclockface.com`,
     and tick Enforce HTTPS. (Or use Cloudflare's proxy/orange-cloud, which handles
     the apex automatically.)
   - Full instructions: https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site
   - DNS propagation takes minutes to ~48 h; HTTPS certs are issued automatically
     once the domain points correctly.
3. **Swap the placeholder store URL.** Once the Amazfit Store listing is live,
   replace `https://store.amazfit.com/` with the real product URL in `index.html`
   — search for the `TODO(store-url)` comments (3 occurrences: hero, pricing, CTA band) —
   then commit and push.
4. **(Optional) Share the link** in the store listing description / social posts to
   drive traffic to the domain.

## Files

```
landing/
├── index.html          # the site (single self-contained page)
├── README.md           # this file
└── assets/
    ├── icon-256.png            # app icon (header logo)
    ├── mockup_face.png         # round face (hero showcase + og:image)
    ├── mockup_face_square.png  # square face
    ├── mockup_aod.png          # Always-On Display
    ├── mockup_settings.png     # on-watch settings
    └── mockup_overview.png     # wide overview strip
```
