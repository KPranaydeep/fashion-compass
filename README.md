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
Normalization (normalize), CSV/JSON adapters (csvParse/importRows), storage (load/save/validateBackup), feature preference estimation (traits), ranking (rank/feedCandidates), interface (render functions). New adapters should provide normalized records with per-field provenance, never credentials, OTPs, addresses, payment data or cookies. Retail-specific behavior is restricted to link normalization, URL-derived suggestions, and outbound discovery. Ranking uses shrinkage toward neutral for sparse signals; a separate fit/appearance signal prevents return reasons becoming generic dislikes. Skip is neutral and cooldown adapts to skip/positive frequency. Budget is a soft penalty; absent attributes do not fabricate facts. A small retro-style prior reflects the initial design theme and decays relative to feedback; the displayed traits are evidence counts, not calibrated probability.

## Imports
Use CSV (UTF-8 with headers) or JSON array. Required: title (also product/name accepted). Optional: id, brand, category (Shirt/T-shirt/Trousers/Other), colour, pattern, fit, fabric, collar, sleeve, style, url (full Myntra product URL), price, observed. Order imports additionally accept status (owned/delivered/kept/retained; returned/cancelled; other statuses unknown), size, paid_price, date. Do not upload raw invoices with addresses/payment info; transcribe or export only garment fields. Order imports intentionally do not assume a purchase for yourself or infer a like. Duplicate product IDs or identical title/brand without an ID are merged; v2 retains separate purchase records when identifying information differs.

## Deployment
GitHub Pages: create a public code-only repository, upload index.html and README.md to main, then Settings > Pages > Deploy from a branch > main / root. No server or paid subscriptions are needed. Use a different local browser profile if you want separate taste histories.

## v2 Universal Purchase Importer
- Wardrobe → Import purchase. Give a full HTTPS product link, PDF invoice, screenshot, pasted text, or any combination. Links are normalized and tracking parameters discarded. Known product IDs match the starter catalogue; unknown links suggest a title/category from the URL, not a live scraped description.
- PDF.js 5.6.205 is vendored under `vendor/` (Apache-2.0 license included). Text-layer PDFs are read locally, at most 30 pages and 25 MB. No invoice file or raw text is uploaded or persisted. Images can be viewed locally and browser-native TextDetector is used when available; otherwise paste recognized text from your phone or manually enter details. Scanned or encrypted PDFs may need manual transcription. The parser conservatively looks for explicit labels and never interprets order totals as item prices.
- Review one or more editable purchase rows before saving. Product identity and purchase instances are separate; date, size, paid line amount, quantity, recipient, status, and opinion belong to each purchase. File fingerprints and optional hashed order references help identify duplicates, with date/size/amount matching as a fallback. Intentional repeated purchases can be confirmed by enabling the duplicate override. No raw order reference, address, payment information or raw invoice is intentionally stored. Confirm parsed fields and remove unintended private information before saving.
- Purchased-but-unrated is neutral. Satisfied +1, love +2, frequently worn +3, poor fit -1.5 on fit features, appearance disappointment -2 on appearance features. Gifts and cancelled purchases contribute no purchase-feedback signal; changing opinion replaces prior opinion for the same purchase. Existing v1 wardrobe and events migrate to v2 on load; keep backups. 
- For a local offline copy, download the full repository (including vendor files) and run `python -m http.server 8000` from the root; open http://localhost:8000. The single HTML alone does not contain the PDF parser. PDF processing on GitHub Pages is self-hosted. No paid service or automatic external catalogue scraping.
