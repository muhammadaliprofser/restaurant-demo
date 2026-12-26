# Zaiqa House Restaurant — Demo Website

**Niche:** Restaurant / BBQ (Pakistan)
**Type:** Single-file static website (`index.html`) — ready for GitHub Pages
**Note:** All names, menu items, prices, reviews and phone numbers are sample/demo content, clearly labelled on the site. Sample number: 0300-1234567.
**Credit:** Demo website by Muhammad Ali — Web Developer

## Features

### Design (3D, premium)
- Premium dark/amber colour scheme with layered-gradient hero banner and mouse tilt/parallax (3D depth: photo, floating price card, badge)
- 3D cards with depth, layered shadows and hover lift/tilt; 3D press-effect buttons
- Real food photos (Unsplash direct URLs) on every dish card, hero, about and gallery — gradient fallback + `onerror` hide so the design never breaks if an image fails
- Fully responsive (mobile / tablet / laptop), mobile-app-like smooth page transitions, sticky header, mobile hamburger menu
- Floating WhatsApp + call buttons (sample number), cart button with live item-count badge

### Pages (JS page-switching, hash routing)
- **Home** (`#home`) — 3D hero, stats, featured dishes, why-choose-us, sample-labelled testimonials, FAQ accordion, order CTA
- **About** (`#about`) — story, layered 3D photos, values
- **Menu** (`#menu`) — full menu, search, category filter, add to cart, "Mere Orders" list
- **Gallery** (`#gallery`) — photo grid with lightbox (prev/next/close, keyboard Esc + arrow keys)
- **Reservation / Contact** (`#reservation`) — table booking form, my reservations, contact/hours/delivery info
- URL hash updates on navigation, direct hash link opens that page, active nav highlighting, no dead links/buttons

### Working features (full-stack feel, front-end demo)
- Menu category filter tabs (Desi / BBQ / Chinese / Fast Food) + live dish search with clear/reset
- **Cart** — add from any dish card, drawer panel with quantity +/−, remove, clear; subtotal + delivery charges (Rs 150, free at Rs 1,500+) + total update live; cart saved in `localStorage` (survives page reload)
- **WhatsApp order** — button opens `wa.me` link with the full cart (items, quantities, totals) pre-filled
- **Checkout form** — name / Pakistani mobile / address validation with inline errors; order saved to `localStorage` and shown in the "Mere Orders" list with order ID, items, totals and status
- **Table reservation** — validation (name, phone, date not in past, time, guests), saved to `localStorage`, listed under "Meri Reservations" with cancel option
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
