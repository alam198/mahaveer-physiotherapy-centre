# Mahaveer Physiotherapy Centre

- **Category:** Physiotherapy / Cupping (Hijama)
- **Status:** Full landing page demo (navbar, hero, results, treatments, price list, how it works, about, reviews, WhatsApp booking)
- **Fonts:** Gabarito / Hanken Grotesk / Tiro Devanagari Hindi (Google Fonts)
- **Colors:** Navy, saffron, sky blue (from the clinic's own bed covers)
- **Note:** Real client. Name, phone, address, hours and rating are placeholders to confirm

## Tech

Single `index.html` using Tailwind CSS (browser CDN), Google Fonts, Lucide icons and GSAP 3 (cdnjs). No build step.

Animations (from the 12 Landing Page Animations guide): hero reveal, count-up stats, bento build, process draw, review shuffle, click → success. All play once and are skipped for visitors who turn on reduced motion.

## Confirm with the client before launch

- Doctor name and qualification, years of experience
- Phone / WhatsApp, email and address: currently TechFami's demo details (+91 99308 70979, info@techfami.com, Hazratganj, Lucknow). Replace with the clinic's own (`WHATSAPP` in the script, every phone link, the maps link)
- Timings
- Stats (86%, 1,248 patients, 4.9 rating, 212 reviews): replace with real numbers
- Reviews: replace the 3 sample reviews with real Google reviews
- Treatment prices (14 rates in the price list section): replace with the clinic's real charges and update the "Updated" date

## Preview locally

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000

## Deploy

This folder is a complete static site. Upload it as-is to Netlify (drag and drop), Vercel, Cloudflare Pages or Hostinger, or serve it from GitHub Pages.
For the final production site, switch from the Tailwind CDN to a Tailwind CLI build.

## Images

Real photos from the client are in `images/`. Replace them with higher-quality photos when the client sends them.
