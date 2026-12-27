# Fashion Compass
Independent, local-first personal style recommender. Static HTML, no build, no service, no account, no API keys. Open index.html or serve the directory, or enable GitHub Pages on its root. Free hosting with a public code-only GitHub repository; private preferences remain in browser local storage, not the repository. Browser storage is neither encrypted nor cross-device synced. Export backups.

## Workflow
- For You: like, dislike, skip, own, swipe (right/left), undo last action.
- Wardrobe: record actual wear, fit, appearance, return status and size.
- Discover: manually add a product or import permitted catalogue data. Personalized search shortcuts open Myntra directly; no background scraping or login.
- Taste: view learned traits, set budget/exploration, import/export all data.

## Data sources
Initial candidates are factual minimal attributes and links manually curated from public indexed Myntra listings and two observed product URLs (Dec 2026). The original garment sketches are illustrative only. Confirm actual images, price, stock and fit on the retailer. No guarantee of fresh inventory. No automated Myntra extraction is implemented; automatic feed expansion requires an authorized catalogue source or user import.

## Modular pipeline
Normalization (normalize), CSV/JSON adapters (csvParse/importRows), storage (load/save/validateBackup), feature preference estimation (traits), ranking (rank/feedCandidates), interface (render functions). New adapters should provide normalized records with per-field provenance, never credentials, OTPs, addresses, payment data or cookies. Retail-specific behavior is restricted to URL validation and outbound discovery. Ranking uses shrinkage toward neutral for sparse signals; a separate fit/appearance signal prevents return reasons becoming generic dislikes. Skip is neutral and cooldown adapts to skip/positive frequency. Budget is a soft penalty; absent attributes do not fabricate facts. A small retro-style prior reflects the initial design theme and decays relative to feedback; the displayed traits are evidence counts, not calibrated probability.

## Imports
Use CSV (UTF-8 with headers) or JSON array. Required: title (also product/name accepted). Optional: id, brand, category (Shirt/T-shirt/Trousers/Other), colour, pattern, fit, fabric, collar, sleeve, style, url (full Myntra product URL), price, observed. Order imports additionally accept status (owned/delivered/kept/retained; returned/cancelled; other statuses unknown), size, paid_price, date. Do not upload raw invoices with addresses/payment info; transcribe or export only garment fields. Order imports intentionally do not assume a purchase for yourself or infer a like. Duplicate product IDs or identical title/brand without an ID are merged; separate purchases of the same product are represented by one wardrobe record in v1.

## Deployment
GitHub Pages: create a public code-only repository, upload index.html and README.md to main, then Settings > Pages > Deploy from a branch > main / root. No server or paid subscriptions are needed. Use a different local browser profile if you want separate taste histories.
