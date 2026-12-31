# NEXUS 3D ELECTRONICS – PUNE (Vercel-Ready Demo Portal)

Self-contained interactive HTML demo portal combining:
- **Interactive 3D Showroom** (Three.js WebGL2 + 2D Mobile Fallback)
- **E-Commerce Storefront** (Search, Compare, Cart, Coupon `PUNE10`, CGST/SGST vs. IGST, Demo UPI HMAC Webhook)
- **Showroom Retail POS** (Barcode/SKU search, Walk-in billing, RBAC discount control, GST Invoice)
- **Multi-Warehouse Immutable Inventory Ledger** (Pune Showroom + Central WH transfers & GRN)
- **Management ERP & MIS** (Revenue/Margin KPIs, RBAC Refund Approvals, Security Audit Logs)
- **Grounded AI Assistant** (Live inventory/pricing grounding + Web Speech Voice Search + AI Risk Alerts)

## Quick Preview in Chrome
1. Unzip `nexus-3d-electronics-pune-vercel.zip`.
2. Double-click `index.html` to open directly in Google Chrome.

## Deploy to Vercel (Zero 404 Errors)
`index.html` and `vercel.json` are placed directly at the project root so Vercel serves the app immediately with SPA fallback routing and security headers.

### Option A: Vercel CLI
```bash
npm i -g vercel
vercel --prod
```

### Option B: GitHub + Vercel Dashboard
1. Push the unzipped folder contents (`index.html`, `vercel.json`, `package.json`, `README.md`) to a new GitHub repository.
2. Import the repository in [Vercel](https://vercel.com/new).
3. Leave **Framework Preset** as `Other`, **Build Command** empty (or default), and **Output Directory** empty (root `.`).
4. Click **Deploy**.
