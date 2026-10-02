# Trailz: design analysis and architecture

Source: Canva site `wonderland-toys.my.canva.site/dahwztmbceu/`, with the homepage at `/`, the product page at `/page-2` and the collection page at `/page-3`.
The pages are Canva Code embeds (Tailwind 3 + Lucide icons). The raw sources are in this folder (`home.html`, `product.html`, `collection.html`).
Every text string, image URL and color, keyed by `data-template-id`, is in `content.txt`.

## 1. What the three pages share
- **Brand:** "Trailz", set as a Fraunces wordmark with very tight tracking (-0.06 to -0.08em).
- **Type:** *Fraunces* 400–600 for every heading. Headings are medium weight, tightly tracked (-0.04 to -0.065em) with short leading (.94–1.05).
  *Work Sans* 400–700 is used for body and UI. Small labels are 600 weight, uppercase, tracked .14–.22em.
- **Palette:** ink, pine and ember on a warm "paper" ground. The product page runs the same palette in dark mode ("coal").
- **Texture:** a fractal-noise film grain sits over the hero and the dark bands. Image hover is a slow 1.035–1.045 zoom.
- **Patterns:** a sticky ink header with blur, a pine announcement bar, a kicker + Fraunces title + side note section head,
  4:5 product imagery, a split editorial (image + copy panel), and a dark newsletter. The footer has a four-column grid on near-black.

## 2. Page inventory

| Homepage | Product page (dark) | Collection page |
|---|---|---|
| Pine announcement bar | Ember announcement bar | Moss announcement bar |
| Ink header: wordmark · Shop/Collections/Journal/About · search, account, cart (ember count), burger | Same header with a wishlist icon; nav in uppercase | Same header; burger on the left on mobile |
| Full-height hero: photo, left-to-right ink gradient, grain, eyebrow, Fraunces H1 "Built for the wild", copy, ember CTA + outline CTA, content bottom-left | Breadcrumb (small caps) | Breadcrumb (chevrons) |
| "The field collection / Gear with a reason to exist" with a side note, 4 product cards (4:5 image, heart, name + short description, price, full-width Add to cart) | Gallery: tall main image, bottom gradient, "Zoom" button, caption note, 4 thumbnails (ember border when active), lightbox | Contained banner (480–535px): photo, gradient, grain, eyebrow, Fraunces title, copy, underlined "Explore the collection" link |
| Editorial split in a rounded pine container: image, then "Trailz standard / Go farther, stay grounded", copy and an underlined link | Info: ember kicker, title + square wishlist button, ember stars "4.9 · 142 trail reviews", description, price row ("Field price" + Fraunces price; "Ready to ship" + shipping note on the right) | Grid header: kicker "Field collection / 08", Fraunces title, live product count |
| Fog band: "Choose your terrain / Start where the trail leads", 4 portrait category tiles with a Fraunces label | Square option buttons (Colour + "Selected: …"; Size + Size guide link + fit note), qty stepper + pine ADD TO CART, outline BUY IT NOW, shield + secure note | Toolbar: outlined FILTER button (drawer), "Sort by" select |
| "Field notes / Stories from outside": 3 journal cards (1.45 image, tag, Fraunces title, "Read field note") | Accordions with Fraunces titles and an ember +: Details, Materials & care, Shipping & returns, Warranty | Sidebar (235px): "Refine" + Clear all, checkbox groups (Weather, Activity, Colour, Size) and a price range |
| Dark newsletter: photo at 30%, centered "The Trailz dispatch / Meet us beyond the trailhead", email + ember "Join the dispatch" | Four-cell feature strip on charcoal: icon, Fraunces title, copy (Waterproof, Windproof, Breathable, Packable) | 3-column product cards on a bone surface: badge, heart, Fraunces name, short description, price + rating, colour dots, black "QUICK ADD" |
| Footer (#101512): wordmark + statement · Shop · Support · Follow the trail · © line | Editorial split on charcoal: "Made for the in-between / Weather is part of the journey" | Full-width editorial strip: photo + 60% ink, "Built as a system / Layer for the long way", link |
| Cart drawer "Your field kit", search overlay, toast | Related products "Complete the kit / You may also like" (dark cards, category label, Fraunces name, price, + button) | Service strip: Free shipping · 30-day returns · Field-tested warranty |
| | Size-guide modal (table) · Buy-now confirmation · lightbox | Light newsletter (#d8dbd3) with an underlined email field and "JOIN US" |

## 3. Design tokens (taken from the Canva source)

| Token | Hex | Where |
|---|---|---|
| Ink | `#171b18` | Header, hero ground, primary text |
| Night | `#101512` | Footer, darkest shade |
| Coal / Charcoal | `#161a18` / `#202622` | Product page ground / surfaces |
| Pine | `#20352a` | Announcement, editorial panel, Add to cart (home), toast |
| Pine (mid) / Moss | `#2f493c` / `#31463a` | Product page Add to cart, filter checks, checkout |
| Ember | `#cd5b32` | Primary CTA, cart count, focus ring |
| Ember (light) | `#efae76` | Accent on dark (kickers, stars, active thumb) |
| Paper / Bone | `#f7f5ef` / `#f3f1ea` | Light grounds |
| Fog / Sage band | `#e1e2dc` / `#d8dbd3` | Category band / light newsletter |
| Card stage | `#dedfd8` · `#e7e6df` | Product image and card surfaces |
| Muted | `#657067` · `#60675f` | Secondary text |
| Mist / Stone | `#eef0ea` / `#a8ada2` | Text / muted on dark |
| Trail green | `#b9d5aa` | "Ready to ship" availability |

These become eight color schemes: Paper, Bone, Fog, Sage, Ink, Pine, Coal and Night.

## 4. Resolving the differences between the pages (brief §44)
The pages agree on fonts and palette, but not on shape:
- The homepage uses pill buttons, 16px image radius and sentence-case buttons.
- The product and collection pages use squared buttons (2px), uppercase .14em labels and square cards.

**Decision:** the theme defaults to the *product/collection* treatment everywhere. Two of three pages use it, it matches the technical-gear voice,
and the product page converts. Buttons are squared with uppercase tracked labels, and cards and images use a 4px radius. The homepage keeps everything else:
the ember hero CTA, the pine "Add to cart" on cards and the rounded pine editorial container (as a soft panel).
Merchants can switch the whole store to the homepage style in **Theme settings › Buttons & shapes**
(button radius 40 = pill, sentence-case labels, card radius 16).

## 5. Gaps in the Canva prototype that the theme fills
- **Fake behaviour:** the cart, search, filters, wishlist, "buy now" modal, ratings, prices and the newsletter are hard-coded in JS.
  The theme replaces all of them with the Shopify cart (AJAX drawer + page), predictive search, Search & Discovery filters,
  `reviews.*` metafields with an app block, dynamic checkout, the customer newsletter form, and a localStorage wishlist that apps can replace.
- **Missing states:** no empty cart, no sold-out or sale state, no variant-unavailable state, no pagination, no 404, password, account or search pages.
- **Ratings:** the cards print "★★★★★ 4.9" as text. The theme shows ratings only when a review app has written data.
- **Currency:** the home page uses ₹ and the collection uses $. All prices use the store's money format.
- **Specs:** "20K membrane" and similar specs are hard-coded copy. The theme adds a metafield-driven specifications section that shows only rows with data.

## 6. Shopify architecture
```
layout/      theme.liquid, password.liquid
sections/    header-group.json → announcement-bar, header
             footer-group.json → footer
             Home:       hero · featured-products · story (band) · collection-tiles · blog-posts · newsletter (cover)
             Product:    main-product · benefits (divided strip) · product-specifications · story (split) · reviews ·
                         product-recommendations (related + complementary) · recently-viewed
             Collection: collection-hero (contained banner) · main-collection (sidebar + drawer + sort) ·
                         story (cover strip) · benefits (divided) · newsletter (inline)
             Utility:    main-cart, cart-drawer, main-search, predictive-search, main-404, main-page, main-blog,
                         main-article, main-list-collections, contact-form, custom-liquid, rich-text, faq,
                         testimonials, promo-banner, slideshow, multicolumn, video, …
snippets/    product-card (trail · field · kit · compact), price, product-form, variant-picker, rating, badge,
             icon, breadcrumb, pagination, responsive-image, cart-item, cart-summary, detail-row, size-guide, …
templates/   JSON for index, product, collection, cart, search, page, page.contact, list-collections,
             blog, article, 404, password, customers/*, plus gift_card.liquid
config/      settings_schema.json (brand, 8 schemes, Trailz palette, typography, buttons & shapes, texture, cards, cart…)
```
**Metafields** (all optional; a row only shows when data exists):
- `custom.kicker`, `custom.subtitle`, `custom.badge`, `custom.media_badge`, `custom.fit_note`
- `custom.weight`, `custom.dimensions`, `custom.packed_size`, `custom.capacity`, `custom.material`
- `custom.waterproof_rating`, `custom.temperature_rating`, `custom.activity`, `custom.terrain`, `custom.season`
- `custom.features`, `custom.care`, `custom.warranty`, `custom.size_guide` (page reference)
