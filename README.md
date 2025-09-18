# BookVista - Static Bookstore

A small, static e-commerce website for purchasing books. Built using only HTML, CSS, and Bootstrap 5. No JavaScript or frameworks are used; all interactions are simulated via static navigation between pages.

## How to run locally

Open `login.html` first (landing page).

Option 1 (open directly):
- Open `login.html` in your browser. From there, click "Login" to go to `index.html`.

Option 2 (serve at localhost):
- Python 3 installed? In this folder run: `python -m http.server 8000`
- Visit: http://localhost:8000 and open `login.html`

This site works fully offline; all pages and assets are local.

## Login Flows
- Customer login: `login.html` → fills form → lands on `index.html`
- Admin login: `admin-login.html` → lands on `admin-dashboard.html`
  - Admin dashboard includes links to catalog, confirmation preview, and contact page. All pages remain static.

## Pages
- `login.html` — Customer login (static validation) with links to signup and admin login
- `signup.html` — Static create account page linking to the storefront
- `admin-login.html` — Static admin login
- `admin-dashboard.html` — Static admin area with navigation
- `index.html` — Home page with hero, profile card, featured books, and quick links
- `catalog.html` — Main shop with static filter sidebar and 8–12 books
- `catalog-price-low.html` — Static catalog variant for price under $10
- `catalog-price-high.html` — Static catalog variant for price $10 and above
- `catalog-genre-fiction.html` — Static catalog variant for Fiction
- `catalog-genre-nonfiction.html` — Static catalog variant for Non-fiction
- `liked.html` — Simulated list of liked books
- `cart.html` — Cart and checkout form; submit navigates to confirmation
- `order-confirmation.html` — Static order confirmation page
- `contact.html` — Contact form (non-functional) and contact details

## Design & Tech
- Bootstrap 5 via CDN
- Custom overrides in `assets/css/styles.css`
- Responsive layout using Bootstrap grid, cards, and forms

## Notes
- All auth flows are simulated; there is no real authentication or authorization without a backend.
- Buttons like "Add to Cart" and "Like" navigate to `cart.html` and `liked.html` to simulate interactions.
- Filters are static; selecting price or genre navigates to pre-filtered pages.
