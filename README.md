# Bazaar Sales Mobile — installable offline app

This is the updated Bazaar Sales Progressive Web App (PWA). It uses a persistent left sidebar on larger screens and a slide-out side menu on narrow phone screens. It can be installed from an HTTPS website and used offline after its first successful load.

## Features

- Product setup with product name, selling price, and stock quantity
- Product setup changes are staged and applied to the sales product list only after clicking **Update Inventory**
- Alphabetically sorted product buttons in the New Sale screen, with each product's available stock shown beneath its name
- Out-of-stock products are disabled
- Cart with plus/minus quantity controls and stock limits
- Cash and GCash checkout, with customer name requested at checkout
- One Sales History record per transaction
- Deleting a transaction restores the stock deducted by that transaction
- Dashboard, sales summaries, product tally, and payment tally
- Excel export with transaction-level Sales Records, product and payment tallies, summary, and alphabetically sorted current Product List including stock quantities
- Local persistence on the device/browser; no cloud synchronization
- Custom in-app prompts and confirmation dialogs

## Inventory behavior

- Enter or edit stock quantities in Product Setup.
- Changes to product details and stock quantities are staged until **Update Inventory** is clicked.
- Once applied, the New Sale product list refreshes and remains alphabetically sorted.
- Checkout deducts the sold quantity from stock.
- Cart quantities cannot exceed available stock.
- Deleting a completed transaction restores the quantity deducted by that transaction.
- Products carried over from an older version may need their physical stock quantities entered in Product Setup before selling.

## Offline behavior

The app shell, manifest, icons, and local Excel export library are cached by the service worker. After opening the deployed app once while online and allowing it to finish loading, it should be available offline. Sales and product data remain in the browser's local storage on that device. Export Excel backups regularly.

A PWA must be served over HTTPS (or localhost for development). Opening `index.html` directly from a file manager does not enable service-worker installation or offline caching.

## Publish / update on GitHub Pages

1. Upload the **contents** of this folder to the root of the GitHub Pages repository, keeping the `vendor/` and `icons/` folders intact.
2. Replace the existing `index.html`, `service-worker.js`, `manifest.webmanifest`, `README.md`, and the `vendor/` and `icons/` folders with the versions in this package.
3. Commit the changes and wait for GitHub Pages deployment to finish.
4. Open the site while online. The service worker cache has been advanced to `bazaar-sales-mobile-v4` so existing installations can fetch the updated app shell.

## Install

### Android

1. Open the GitHub Pages HTTPS URL in Chrome.
2. Choose **Install app** or **Add to Home screen** from the browser menu.
3. Launch Bazaar Sales from the home screen.

### iPhone / iPad

1. Open the GitHub Pages HTTPS URL in Safari.
2. Tap **Share** → **Add to Home Screen**.
3. Launch Bazaar Sales from the home screen.

## Storage and backup

Data is stored locally in the browser profile on each device. It is not automatically shared between devices or users. Clearing browser/site data may erase records. Export the Excel workbook regularly and keep the backups somewhere safe.

## Local preview

With Python installed, run this command from this folder:

```sh
python -m http.server 8080
```

Then open `http://localhost:8080`.

## Package contents

- `index.html` — application interface and behavior
- `service-worker.js` — offline cache and update management
- `manifest.webmanifest` — installable app metadata
- `vendor/xlsx-offline.js` — local Excel workbook writer
- `icons/` — app icons
