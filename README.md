# Trailz: Shopify OS 2.0 theme for hiking & outdoor gear

Trailz is converted from the Canva design "Trailz — Built for the wild" (homepage, product page and collection page).
It uses Fraunces + Work Sans, an ink / pine / ember palette on warm paper, film grain on photos, and a dark product page.

- **Merchant setup, metafields and apps:** [GETTING-STARTED.md](GETTING-STARTED.md)
- **Design analysis and architecture:** [`_design-source/ANALYSIS.md`](_design-source/ANALYSIS.md)

## Structure
```
assets/      theme.css (tokens + components) · theme.js (vanilla) · component-product.css · section-field.css (14 field sections) · section-*.css
config/      settings_schema.json (9 color schemes, Trailz palette, typography, buttons & shapes, outdoor visual style, cards, cart…)
layout/      theme.liquid · password.liquid
locales/     en.default.json
sections/    header-group.json · footer-group.json · hero · featured-products · story · collection-tiles · blog-posts ·
             newsletter · main-product · product-specifications · benefits · reviews · product-recommendations ·
             collection-hero · main-collection · main-cart · main-search · footer · custom-liquid · …
snippets/    product-card · price · product-form · variant-picker · product-specs · size-guide · facet-values · rating ·
             badge · icon · breadcrumb · pagination · responsive-image · cart-item · cart-summary · detail-row · …
templates/   JSON templates (index, product, collection, cart, search, page, page.contact, page.wishlist,
             list-collections, blog, article, 404, password, customers/*) + gift_card.liquid
```

## Develop
```bash
shopify theme dev --store <store>.myshopify.com
shopify theme check
```
Push only the files you changed, so edits made in the theme editor aren't overwritten.
Push sections before the templates that use any new setting IDs.
