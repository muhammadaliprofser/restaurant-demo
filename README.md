# Zaiqa House Restaurant — Demo Website

**Niche:** Restaurant / BBQ (Pakistan)
**Type:** Single-file static website (`index.html`) — ready for GitHub Pages
**Note:** All names, menu items, prices, reviews and phone numbers are sample/demo content, clearly labelled on the site. Sample number: 0300-1234567.
**Credit:** Demo website by Muhammad Ali — Web Developer

> **Note:** This demo is a static preview. The client's final website will be built on WordPress with hosting, an admin panel and a database.

> **Language:** All website copy is in professional English (converted 2026-12-26). Dish names such as Chicken Karahi and Biryani are kept as standard English menu names.

> **Colour palette — bold professional mix: Brown + Gold + Amber (2026-12-26):** rich deep brown base/sections `#2b170b` / `#3d2110` (deepest `#1e0f06`, warm brown `#54300f`), antique gold highlights/badges/headline accents `#d9a441` / bright gold `#efc25e` / pale gold `#f3d98b`, burnt amber primary buttons/prices `#b45309` (hover `#92400e`, deep shadow `#6b2f08`, bright amber price on dark `#f59e0b`), cream balance `#fff8ec` / `#f7ead2`. Bold but natural grading — one warm family, no neon. Solid professional buttons with clean hover, soft warm-brown glass cards, natural dark-brown photo overlays, gentle warm photo grading kept (`saturate(.92) contrast(1.02) sepia(.07)`). Muted green `#22704a` remains only as the functional WhatsApp/success colour; brick `#9e4034` only for form errors/danger actions.

> **Professional features (2026-12-26):** above-the-fold hero, sticky header, responsive breakpoints (1280/1024/820/560), skeleton loading for signature dishes/menu/gallery, bento gallery grid, light/dark theme toggle saved in `localStorage` (`zaiqa_theme_v1`, shared by index/privacy/terms/404), hero parallax + tilt, fluid typography with `clamp()`, clear keyboard focus rings, WCAG AA contrast in both themes, consistent gutter/spacing tokens (`--gutter`, `--space-*`), semantic breadcrumbs on inner pages, scroll-snap rails on touch widths, designed empty states (cart/orders/reservations/no results), mega menu with the four menu categories, scroll-driven progress bar + view-timeline zoom (IntersectionObserver reveal fallback), and transparent ghost secondary buttons. No dark patterns.
>
> **Design rules applied:** no decorative dish badges (only the price label; category filter tabs stay because they are functional), repeated sample labels trimmed to one clear disclosure per context, no italics in the UI, one Brown+Gold+Amber design system (buttons/cards/spacing/typography), large real dish photos with readable amber prices, hero/chef-special as the biggest feature, related content grouped with consistent spacing, clear CTAs ("View Menu & Order", "Add to Cart", "Place Order"), matching gold-tile icons, stronger contrast in both themes, loading spinner states on checkout/reservation/WhatsApp submit, useful copy only, and a clean spacing/title hierarchy.

## REDESIGN 2026-12-26 — "real website" version (user ne purana design reject kiya tha)

Purana design mukammal replace: ab ye ek asal premium restaurant website jaisi lagti hai —
bari real food photo hero, floating glass cards, marquee offers, category photo cards,
har dish ki apni asal Unsplash photo, dark/amber editorial style (Playfair Display + Manrope).

### Skill packs se liye gaye ideas (repo code copy/run NAHI kiya, sirf techniques)
- **MengTo 3D Web Skills** (`glass-dark-ui`, `marquee-loop`, `animation-on-scroll`, `beautiful-shadows`):
  dark glassmorphism floating cards (rating/delivery/chef-special) with backdrop blur + gradient borders,
  seamless duplicated offers marquee (hover par pause, reduced-motion safe),
  IntersectionObserver scroll-reveal, layered neutral elevation shadows cards/hero par.
- **Agami Design Skills** (`agami-ui`, `agami-motion`, `agami-3d`): consumer "Persuade" surface vivid energy par,
  ek clear point of view (dark charcoal + amber + cream editorial), har state handled
  (empty cart/orders/reservations, no-results, inline form errors), motion jo samjhaye —
  hero parallax/tilt, animated counters, page transitions; reduced-motion fallback.
- **Oil UI**: ek design north-star — "real flavour, a warm gathering atmosphere" — composition, type, colour,
  photos sab usi taraf; jo element contribute na kare woh hata diya; restraint ke saath ek strong hero moment.
- **UI/UX Pro Max**: design tokens (CSS variables), WCAG-friendly contrast (amber-on-dark, dark text on cream),
  44px+ touch targets, mobile-first responsive (375/768/1024/1440), ek primary CTA per viewport,
  heading hierarchy, 150–300ms hover transitions, prefers-reduced-motion.
- **Walk-In**: pehli screen visitor ko jagah ke andar le jaye — full-bleed real restaurant photo hero,
  layered depth (photo → gradient → glass cards), scroll par parallax; aakhir mein real action
  (menu order / table reservation / WhatsApp), sample cheezein clearly labelled.
- **Marketing Skills** (`cro`, `copywriting`): 5-second value proposition ("Real Flavour, In Every Bite"),
  ek primary conversion goal (order), benefit-first copy in professional English,
  trust signals (free delivery threshold, payment options, sample-labelled reviews), friction kam —
  WhatsApp order ek click, checkout sirf zaroori fields.
- **Immersive 3D Website**: spectacle + readability dono — deepest 3D hero mein (tilt/parallax/glass),
  menu listing pretty dimensional lekin dish naam/prices bare aur saaf parhne wale, kabhi rotated nahi;
  sample naam/prices/number labelled; tez load (lazy images, sized Unsplash widths, koi heavy library nahi).

### Naya design — kya kya hai
- Layered hero: bari real restaurant/food photo background + parallax scroll + mouse tilt,
  floating glass cards (4.9★ sample rating, 30–45 min delivery, chef special with photo),
  animated gradient headline, 3D press buttons, trust points.
- Offers marquee, 4 category photo cards (click → menu usi category par khulta hai),
  signature dishes, animated stats counters, why-us glass cards, about collage with floating badge,
  sample testimonials, FAQ accordion, photo CTA band.
- Har dish ki APNI asal Unsplash photo (12 dishes, 12 alag photo IDs — karahi/biryani/nashta/tikka/
  platter/malai-boti/chow-mein/fried-rice/manchurian/burger/pizza/fries), alt text, lazy loading,
  `onerror` fallback photo — illustrated placeholder koi nahi.
- 3D dish cards: pointer tilt, hover photo zoom, price badge photo par, naam/price hamesha readable.
- Pages: Home / About / Menu / Gallery / Reservation (hash routing, direct link se page khulta hai).
- Features: menu filter + live search, full cart drawer (quantity +/−, remove, clear, subtotal,
  delivery Rs 150 / Rs 1,500+ FREE, total, localStorage), WhatsApp order poori cart ke saath,
  checkout order save + "My Orders", table reservation + cancel ("My Reservations"),
  FAQ, sample testimonials, floating WhatsApp/call (0300-1234567 sample), gallery lightbox
  (prev/next/Esc/arrow keys), cookie banner, toast notifications. `href="#"` zero — har button kaam karta hai.

## Features (pehle se mojood, redesign mein barqarar)

### Design (3D, premium)
- Premium dark/amber colour scheme with layered-gradient hero banner and mouse tilt/parallax (3D depth: photo, floating price card, badge)
- 3D cards with depth, layered shadows and hover lift/tilt; 3D press-effect buttons
- Real food photos (Unsplash direct URLs) on every dish card, hero, about and gallery — gradient fallback + `onerror` hide so the design never breaks if an image fails
- Fully responsive (mobile / tablet / laptop), mobile-app-like smooth page transitions, sticky header, mobile hamburger menu
- Floating WhatsApp + call buttons (sample number), cart button with live item-count badge

### Pages (JS page-switching, hash routing)
- **Home** (`#home`) — 3D hero, stats, featured dishes, why-choose-us, sample-labelled testimonials, FAQ accordion, order CTA
- **About** (`#about`) — story, layered 3D photos, values
- **Menu** (`#menu`) — full menu, search, category filter, add to cart, "My Orders" list
- **Gallery** (`#gallery`) — photo grid with lightbox (prev/next/close, keyboard Esc + arrow keys)
- **Reservation / Contact** (`#reservation`) — table booking form, my reservations, contact/hours/delivery info
- URL hash updates on navigation, direct hash link opens that page, active nav highlighting, no dead links/buttons

### Working features (full-stack feel, front-end demo)
- Menu category filter tabs (Desi / BBQ / Chinese / Fast Food) + live dish search with clear/reset
- **Cart** — add from any dish card, drawer panel with quantity +/−, remove, clear; subtotal + delivery charges (Rs 150, free at Rs 1,500+) + total update live; cart saved in `localStorage` (survives page reload)
- **WhatsApp order** — button opens `wa.me` link with the full cart (items, quantities, totals) pre-filled
- **Checkout form** — name / Pakistani mobile / address validation with inline errors; order saved to `localStorage` and shown in the "My Orders" list with order ID, items, totals and status
- **Table reservation** — validation (name, phone, date not in past, time, guests), saved to `localStorage`, listed under "My Reservations" with cancel option
- FAQ accordion, testimonials clearly labelled "Sample Review", toast notifications

### Security & SEO
- No secrets, keys or passwords anywhere in the code
- All form inputs validated and sanitised; user data is only ever inserted with `textContent` (never `innerHTML`), so script injection through form fields is not possible
- Content-Security-Policy meta tag allowing only Google Fonts, Unsplash images and inline CSS/JS
- SEO meta title/description, Open Graph tags, semantic HTML (`header`/`nav`/`main`/`section`/`article`/`footer`), ARIA labels

## Real client version (backend note)

This demo is front-end only: cart, orders and reservations are stored in the visitor's browser (`localStorage`) to demonstrate the full flow.

For a real client, the production version will include:

- **Backend + admin panel** — orders and reservations go to the restaurant's admin dashboard (new-order alerts, status updates: received → preparing → delivered), menu/prices editable from admin
- **Database** — orders, customers, menu items and reservations stored server-side with backups
- **Secrets stay private** — API keys, database credentials and payment secrets live only in a server-side `.env` file that is **never** committed to a public repo (`.env` stays in `.gitignore`); the public repository contains no secrets
- Real restaurant name, menu, prices, photos, WhatsApp number and payment details (Easypaisa/JazzCash) replace all sample content

## HAR WEBSITE CHECKLIST (19 items) — status 2026-12-26

Implemented in this folder (not yet published by this task):

- [x] 1. `sitemap.xml` + `robots.txt` — sitemap lists home, `privacy.html`, `terms.html` (absolute URLs, lastmod 2026-12-26); robots allows all and points to the sitemap
- [x] 2. Privacy Policy page — `privacy.html` (order/reservation data, cookies/localStorage, sample note)
- [x] 3. Terms and Conditions page — `terms.html` (sample order/delivery/reservation terms)
- [x] 4. Cookie consent banner — Accept/Decline, choice saved in `localStorage` (`zaiqa_cookie_consent_v1`), banner does not reappear, Privacy Policy link included
- [x] 5. Secrets hidden — secrets scan done: no password/API key/token in any file; `.env` (real client) stays private and is never committed
- [x] 6. Social preview image — `og-image.svg` (1200×630, name + "Menu, Order & Reservation"), Open Graph + Twitter `summary_large_image` tags with absolute image URL
- [ ] 7. Force HTTPS — **publish step:** GitHub repo → Settings → Pages → tick **Enforce HTTPS** after publishing (cannot be set from code; verify live after publish)
- [x] 8. Mobile responsive — mobile / tablet / laptop layouts, hamburger menu, sticky header with `scroll-margin-top: 90px`
- [x] 9. Meta title + meta description on every page (home, privacy, terms, 404) + canonical URLs
- [x] 10. Custom 404 page — `404.html` with working Home button (`/restaurant-demo/`)
- [x] 11. Image alt text on every image (static, dish cards, cart thumbs, gallery, lightbox)
- [x] 12. Compressed images — Unsplash `auto=format&fit=crop&q=75` with sized widths; `loading="lazy"` everywhere except hero (`loading="eager"` + `fetchpriority="high"`)
- [x] 13. Fast page load — lazy images, sized image widths, no heavy libraries, single-file home page
- [x] 14. Colour contrast — muted/eyebrow/green text darkened for readable contrast on light backgrounds; amber-on-dark kept high contrast
- [x] 15. Favicon — `favicon.svg` ("ZH" dark/amber) linked on every page
- [x] 16. No broken/dead links — zero `href="#"`; footer Privacy/Terms links; all internal links checked
- [x] 17. Form validation — name/phone/address/date/time/guests/payment validated in JS + HTML attributes, inline errors
- [x] 18. Spam protection — honeypot hidden field `website_hp` in checkout + reservation forms; JS silently blocks submissions when filled
- [x] 19. Analytics — placeholder comment only in `index.html`; **no fake ID**. Real client site: add the client's own Google Analytics 4 measurement ID (and allow Google Tag Manager / Analytics in the CSP)

### Publish notes

- **Force HTTPS:** after pushing to GitHub Pages, open repo **Settings → Pages** and enable **Enforce HTTPS**, then verify the live site loads over `https://`.
- **Analytics:** demo has no Analytics ID by design (placeholder comment in `index.html` head). Only add a real client's own GA4 ID on the real site — never a fake/demo ID.
- Live base URL: https://muhammadaliprofser.github.io/restaurant-demo/
