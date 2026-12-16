# SOLAIRE ATELIER — Sun-Kissed Craft, Modern Form

A production-ready, animated multi-page static e-commerce storefront for an Indian demi-fine & 316L stainless steel jewellery brand, engineered for zero-build **GitHub Pages** hosting.

## Architecture & Pages
- `index.html` — Animated editorial homepage with staggered hero entrance, dual-track marquee, 8-category showcase, New Arrivals, interactive Lookbook hotspots, and Bestsellers
- `collections.html` — Full product catalogue with live Category, Material, Price Range slider, and Sort filters
- `product.html` — Dynamic Product Detail Page (`product.html?id=...`) with thumbnail gallery, PIN-code delivery estimator, WhatsApp enquiry, and care accordions
- `lookbook.html` — Editorial Lookbook with one-click Shop-the-Look bundles
- `gifting.html` — Interactive Gift Box Builder (automatic 10% bundle discount on 2+ pieces)
- `story.html` — Brand story, 316L stainless steel overview, and jewellery care guide
- `contact.html` — Concierge contact form, interactive Order Tracker, and Shipping/Return policies
- `404.html` — Custom branded fallback page for GitHub Pages
- `css/main.css` & `js/app.js` — Shared animations (`IntersectionObserver`), `localStorage` cart/wishlist/orders state, and responsive drawers

## Technology Stack
- **Frontend:** Semantic HTML5, Tailwind CSS (`3.4.17`), Custom CSS3 Animations (`css/main.css`), Vanilla ES6+ JavaScript (`js/app.js`)
- **Icons & Typography:** Lucide Icons (`0.460.0`), Google Fonts (`Cormorant Garamond` & `Inter`)
- **Hosting & CI/CD:** GitHub Pages + `.github/workflows/pages.yml`

## Local Setup
1. Extract the archive or clone the repository.
2. Serve locally with any static server (so relative paths and clean browser behavior match production):
   ```bash
   npx serve .
   # or: python3 -m http.server 8000
   ```
3. Open `http://localhost:8000` in your browser.

## Configuration
- Update `SOLAIRE_CONFIG` in `js/app.js` with your real `supportEmail`, `whatsappNumber`, and shipping thresholds.
- Reference `.env.example` if connecting a backend or payment gateway (e.g., Razorpay) in the future.

## Deploying to GitHub Pages
1. Create a new public repository on GitHub (recommended name: `solaire-atelier-storefront`).
2. Push all files from this folder to the `main` branch.
3. In GitHub, go to **Settings → Pages → Build and deployment → Source** and select **GitHub Actions** (or **Deploy from a branch: `main` / `/ (root)`**).
4. Your site will publish automatically via `.github/workflows/pages.yml`.
