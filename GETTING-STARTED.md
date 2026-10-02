# Trailz: setup guide

Trailz is a Shopify Online Store 2.0 theme for hiking, camping and outdoor gear, converted from the Trailz Canva design.
It uses Fraunces + Work Sans, an ink / pine / ember palette on warm paper, film grain on photos, and a dark "coal" product page.

## 1. Install
1. Go to **Online Store › Themes › Add theme › Upload zip file** and choose `trailz-outdoor-theme.zip`.
2. Click **Customize**. Every section, block, color and font can be changed there.
3. *(Developers)* Run `shopify theme dev --store your-store.myshopify.com` from this folder.

**Dependencies:** none. JavaScript is vanilla, and Fraunces and Work Sans load from Google Fonts.
To use Shopify's font library instead, untick *Theme settings › Typography › Use Trailz fonts*.

## 2. Photography to add
Until you add photos, the theme shows line drawings of gear. The original Canva photos are listed in `_design-source/content.txt`.

| Where | Image | Tip |
|---|---|---|
| Hero | Wide landscape, 2400px+ | The left side is shaded for text. Add a separate portrait crop for phones |
| "Start where the trail leads" tiles | One per tile | Uses the collection image when none is set |
| Editorial panels (home, product, collection strip) | Lifestyle photos | Landscape |
| Newsletter (home) | Moody landscape | Shown at 30% under a dark wash |
| Collection banner | Collection image | Wide landscape |
| Product gallery | Product media | The landscape stage matches Canva. *Product information › Main image shape* also offers square or 4:5. Video and 3D are supported |

## 3. Color schemes
| Scheme | Name | Used for |
|---|---|---|
| 1 | Paper `#f7f5ef` | Homepage, cart, pages |
| 2 | Bone `#f3f1ea` | Collection page |
| 3 | Fog `#e1e2dc` | Category band |
| 4 | Sage `#d8dbd3` | Light newsletter |
| 5 | Ink `#171b18` | Header, hero, dark newsletter, collection banner |
| 6 | Pine `#20352a` | Announcement bar, homepage editorial panel |
| 7 | Coal `#161a18` | Product page |
| 8 | Night `#101512` | Footer |
| 9 | Charcoal `#202622` | Product feature strip and editorial panel |

*Theme settings › Colors › Trailz palette* holds pine, ink, ember (the accent CTA), ember on dark, the image stage, availability, badges and stars.

## 4. Buttons & shapes: one decision to review
The Canva pages disagree on shape. The homepage uses pill buttons and rounded images; the product and collection pages use squared, uppercase buttons.
Trailz defaults to the **squared** style everywhere, so the three pages read as one theme.
For the homepage look, go to *Theme settings › Buttons & shapes* and set Button radius to 40, Button labels to sentence case, and Card/Image radius to 16.

## 5. Menus (Online Store › Navigation)
- **Main menu**, e.g. Shop · Collections · Journal · About. Nested links become dropdowns, and a third level becomes a mega menu.
- **Footer:** set the *Shop* and *Support* menus. *Follow the trail* lists the profiles from *Theme settings › Social media*,
  or a fallback menu if none are set.

## 6. Product page
**Info column:**
1. Kicker (`custom.kicker`, then `custom.badge`, then product type)
2. Title with a wishlist button
3. Rating
4. Short description
5. **Field price** and **Ready to ship** (live per variant, with low-stock and sold-out states)
6. Option buttons and colour swatches (or dropdowns), with **Size guide** and a fit note on size options
7. Quantity and Add to cart, then Buy it now
8. Secure note
9. Accordions: Details, Materials & care, Shipping & returns (store policy), Warranty

**Below the info column:** feature strip (Waterproof / Windproof / Breathable / Packable blocks), **Product specifications**,
the editorial panel, Reviews, **Complete the kit** (related) and **Complete your adventure** (complementary).
Both recommendation sections hide when empty, and either can use hand-picked products instead.

> The feature-strip blocks are editable template content and appear on every product that uses the default template.
> For non-apparel gear, duplicate the product template (e.g. `product.camp`), change or remove the strip, and assign it to those products.

**Size guide:** pick a page in *Product information › Size guide page* (tables are styled), or set a product's
`custom.size_guide` (page reference) or `custom.size_guide_text` (rich text) metafield.

## 7. Product metafields (optional; anything empty is hidden)
**Settings › Custom data › Products › Add definition**, namespace `custom`:

| Key | Type | Shows in |
|---|---|---|
| `kicker` | Single line text | Product kicker ("Technical outerwear / 2026") |
| `subtitle` | Single line text | Short description on cards ("3-layer alpine shell") |
| `badge` | Single line text | Card badge ("New", "Best seller"). A `badge:New` tag also works |
| `media_badge` | Single line text | Caption on the main product image |
| `fit_note` | Single line text | Under size options |
| `highlights` | List of text | Feature chips block |
| `weight`, `dimensions`, `packed_size`, `capacity` | Weight / dimension / volume / text | Specifications |
| `material`, `waterproof_rating`, `temperature_rating` | Text or number | Specifications, plus *Materials & care* for `material` |
| `activity`, `terrain`, `season`, `durability` | Text or list of text | Specifications. Also useful as Search & Discovery filters |
| `features` | Rich text | Accordion |
| `care`, `warranty` | Rich text | Accordions |
| `size_guide` / `size_guide_text` | Page reference / rich text | Size-guide dialog |

## 8. Apps (free)
- **Shopify Search & Discovery:** collection filters (availability, price, type, vendor, size, colour, and metafields such as
  activity, terrain or season), plus complementary products for *Complete your adventure*.
- **A reviews app** (Judge.me, Okendo, Shopify Product Reviews…): stars on cards and the product page come from the standard
  `reviews.rating` metafields. Add the app's block to the **Reviews** section, which provides review cards and breakdowns.
  Trailz never shows invented ratings or reviews.

## 9. Collection page
- **Collection banner:**
  - Breadcrumb and a contained photo banner with an eyebrow.
  - The collection title as H1, the collection description, and an "Explore the collection" link.
  - Optional category links.
- **Product grid:**
  - Kicker and heading, plus a live count ("8 pieces for the weather").
  - Filter and Sort toolbar, with the **Refine** sidebar on desktop. The Filter button collapses and expands it.
  - A drawer with Apply / Clear on tablet and phone, where the toolbar sticks under the header.
  - *Field* cards, an optional in-grid promo, and Load more.
- **Below the grid:** photo strip ("Layer for the long way"), service strip and underlined newsletter.

## 10. Sections
- **Home (Canva order):**
  1. Hero
  2. Featured products ("Gear with a reason to exist")
  3. Image with text (rounded pine panel)
  4. Collection tiles (fog band)
  5. Blog posts ("Stories from outside")
  6. Newsletter (photo cover)

**Field sections** (Add section in the editor; all share `assets/section-field.css` and follow the theme tokens):

| Section | What it does |
|---|---|
| **Multicolumn** | Photo cards, surface cards, divided icons or numbered steps; swipes on mobile |
| **Multirow** | Alternating photo/copy rows, optional rounded panels, numbering and a featured product with real price |
| **Video reviews** | TikTok/Reels-style 9:16 cards; muted autoplay in view, tap to play, unmute; tag a product |
| **As seen on** | Press logos as a strip, scrolling marquee, or logo + quote cards; greyscale until hover |
| **Stats band** | Big figures that count up once in view, optional photo background |
| **Route cards** | Trail guides with distance, elevation, time and a difficulty meter; link to blog articles |
| **Pack checklist** | Tick-off packing list saved on the shopper's device, progress bar, items can link to products |
| **Layer system** | Base / mid / shell steps with real products and an **Add the full system** button (one Cart API request) |
| **Conditions** | Rain / wind / cold… meters rated 1–5 beside a photo |
| **Field team** | Ambassador cards with portrait, discipline, location, quote and go-to gear |
| **Basecamps** | Store locations: photo, address, hours, phone, services and a directions link |
| **Product anatomy** | Image with numbered hotspots (placed by %), synced with a feature list |
| **Impact** | Progress bars for footprint goals, filling on scroll |
| **Manifesto** | Full-bleed photo with one large statement, gentle pointer parallax |

Presets ship with placeholder names and quotes ("Publication 1", "Customer name"). Replace them with real press,
customers and figures before publishing; the theme never invents reviews or press.

**Also available:** Benefits, Testimonials, Promotional cards, Slideshow, Collection tabs, Featured product, Comparison table,
FAQ, Timeline, Collage, Shop the look, Shoppable gallery, Video, Countdown, Marquee, Rich text, Statement strip, Trust strip,
Recently viewed and **Custom Liquid**.

**QA page:** `templates/index.sections-demo.json` (`?view=sections-demo`) stacks every field section. It is git-ignored
and excluded from the release zip because it references dev-store products.

## 11. Known limitations
- Images can't be shipped inside a theme, so add your photography in the editor (see §2).
- The browser-based wishlist and recently viewed lists live on the shopper's device. Turn the wishlist off if you install a wishlist app.
- Filters reload the page with the new URL, which keeps results shareable and indexable.
