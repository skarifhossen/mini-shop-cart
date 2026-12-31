# Mini Shop with Working Cart

A responsive demo storefront using JavaScript product objects and a working cart.

## Features
- Dynamic product cards rendered from an array of objects.
- Add items, change quantities and remove items using product IDs.
- Live item count, subtotal and total calculation.
- Checkout preview modal. No card or payment details are requested.
- Empty-cart and last-item removal states are handled.

## Run locally
Open `index.html` in a browser.

## Publish with GitHub Pages
1. Create a GitHub repository named `mini-shop-cart`.
2. Upload `index.html`, `style.css`, `script.js` and `README.md`.
3. Open **Settings → Pages**.
4. Select **Deploy from a branch**, choose `main` and `/ (root)`, then save.
5. Copy your published GitHub Pages URL.

## Submission note
I chose the small shop with a working cart. Products are rendered from JavaScript objects. The subtotal is calculated by multiplying each numeric product price by its quantity, then adding all line totals. Delivery is free in this demo, so the total equals the subtotal. The checkout modal previews the order without collecting payment details.