# Beauty Store Pro — starter template

A responsive Arabic/English beauty-store storefront built with React + Vite. It is a standalone project and does not require Figma to run.

## Requirements
- Node.js 18+ (20+ recommended)
- npm

## Run locally
1. Extract `beauty-store-pro.zip`.
2. Open a terminal in the extracted `beauty-store-pro` folder.
3. Run:
   ```bash
   npm install
   npm run dev
   ```
4. Open the local address printed by Vite (usually http://localhost:5173).

## Create production build
```bash
npm run build
npm run preview
```
The production files are generated in `dist/`. Upload that folder to any static hosting provider, or deploy the project to a Node-compatible hosting service.

## Customize
- Store name, phone and currency: edit the `config` object near the top of `src/main.jsx`.
- Products, prices, categories and images: edit the `products` array in `src/main.jsx`.
- Colors and layout: edit CSS variables / styles in `src/style.css` (main accent is `#c47d94`).
- Language: use the language control in the header to switch Arabic RTL and English LTR.

## Included demo interactions
- Product category filters and search
- Product quick view
- Add/remove cart items and quantity controls
- Favorites list
- Demo checkout form

## Important limitations
This is a front-end starter template. Checkout is a demo only: it does not charge payments, store orders on a server, send WhatsApp messages, or connect to inventory. A real store needs a backend/database and a payment/shipping integration. Product photos are loaded from Unsplash URLs, so an internet connection is required for those images. Replace them with properly licensed store images before commercial deployment.

## License
This starter package is supplied for customization. Verify the licenses of any images, fonts, and third-party services you choose before redistributing or using them commercially. No Al Sami Beauty logo, phone number, address, or branded product assets are included.
