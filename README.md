# WishBloom — Birthday Website Template Store

Tagline: *Every Birthday Deserves a Beautiful Surprise.* 🌸

Static site (no build step, no external dependencies) — works offline and on GitHub Pages.

## Structure

```
site/
  index.html                 Central gallery with category filters
  products/<slug>.html       Product page per template (price, features, hosting, order steps)
  templates/<slug>/index.html  Live demo of each master template
```

## Templates & Prices (INR)

| Template | Category | Package | Price | Hosting |
|---|---|---|---|---|
| Romantic Rose Glow (`romantic-rose-glow`) | Romantic | Standard | ₹249 | 90 days |
| Bestie Confetti Pop (`bestie-confetti-pop`) | Friendship | Basic | ₹99 | 30 days |
| Family Golden Memories (`family-golden-memories`) | Family | Standard | ₹199 | 90 days |
| Cute Pastel Balloons (`cute-pastel-balloons`) | Cute | Basic | ₹149 | 30 days |
| Premium Black & Gold (`premium-black-gold`) | Premium | Luxury | ₹799 | 1 year |
| Anime Starlight Dream (`anime-starlight-dream`) | Anime | Premium | ₹499 | 6 months |
| Special 18th Milestone (`special-18th-milestone`) | Special | Standard | ₹299 | 90 days |

Hosting: Basic 30 days, Standard 90 days, Premium 6 months, Luxury 1 year.
Renewal is the same template price, disclosed before payment. No hidden charges.

## Ordering

Customers DM **WISHBLOOM** on Instagram **@wishbloomfor.you**. There is no
payment integration on this site; a secure payment link is shared only after
order confirmation, and customization starts only after verified payment
(never from a screenshot alone).

## Customizing a customer copy (IMPORTANT)

1. **Never modify a master template** in `templates/`.
2. Copy the chosen template folder to a separate customer project folder
   (keep customer private info/photos out of public repositories).
3. In the copy, replace: recipient name, sender name, countdown target date,
   gallery placeholders with customer photos, personal message, colours/music.
4. Test: spelling, names, date, buttons, music toggle, images, animations,
   mobile view, and the live URL before delivery.

## Deploying to GitHub Pages

1. Push this `site/` folder contents to a GitHub repository (account:
   seezuofficial) — do not overwrite existing repositories without permission.
2. In the repo: **Settings → Pages → Build and deployment → Deploy from a
   branch**, choose the branch and root folder, then Save.
3. Wait for the Pages URL, open it, and verify gallery, every demo link,
   product pages, music and animations on mobile before sharing.
4. Customer copies deploy the same way from their own separate project/folder.

## Notes

- All designs and artwork are original; gallery images are CSS/SVG-style
  placeholders, music is generated in-browser with WebAudio (no audio files).
- No testimonials, sales figures or customer data are shown anywhere.
