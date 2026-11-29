# LANA — Shopify Online Store 2.0 theme

This branch converts the original LANA landing page into a Shopify theme structure.

## Theme files
- `layout/theme.liquid` — global layout, RTL Arabic storefront, announcement and footer
- `templates/index.json` — editable homepage
- `templates/product.json` — product page template
- `sections/home-hero.liquid` — editable Arabic homepage hero
- `sections/main-product.liquid` — product gallery, variants, price, add-to-cart form and product features
- `assets/lana.css` — responsive LANA styling
- `config/settings_schema.json` — theme editor settings
- `locales/ar.default.json` — Arabic locale strings

## Install
In Shopify Admin, go to **Online Store → Themes → Add theme → Connect from GitHub**, choose this repository and the `shopify-theme` branch. Preview it before publishing.

The original `main` branch remains unchanged. Product images, price, title and variants are read from Shopify product data.
