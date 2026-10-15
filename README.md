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

## Keeping in step with the store builder

The store builder's copy (`store-builder/themes/trailz/src`) is the live version. It has these, applied there:
- the hardening passes
- the theme editor in nine languages (`t:` keys, `locales/*.schema.json`)
- the add-ons kits in `scripts/theme-addons`, including the product-information blocks: Emoji benefits, Urgency text, Clickable discount, Shipping checkpoints and Quantity selector

This repo was synced from that copy on 2026-10-15.

After changing files here:
1. Commit, then import the theme: `node scripts/import-theme.mjs trailz ../trailz-outdoor-theme`
2. Key and translate any new editor labels:
   - `node scripts/theme-schema-i18n.mjs trailz`
   - `railway run node scripts/i18n-translate.mjs schema`
3. Copy `themes/trailz/src` back here, so the two stay identical.

Never import an older checkout of this repo: it would undo the fixes made in the app.
