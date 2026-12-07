# Nova Inventory

Phone app for logging product sales and restocks at Nova Bariatrics & General Surgery.

- **The app page** (`index.html`) is hosted here on GitHub Pages, so the phone camera can scan barcodes live.
- **The data** lives in the clinic's Google Sheet. The page talks to it through a Google Apps Script web app (the `API_URL` near the top of the script in `index.html`).

Barcode scanning uses [html5-qrcode](https://github.com/mebjas/html5-qrcode) v2.3.8 (Apache-2.0, see `html5-qrcode-LICENSE.txt`).
