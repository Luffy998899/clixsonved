# Clixsonveda storefront design specification

Dawn 16.2.0 · Shopify Online Store 2.0 · 9 December 2026

## Live reference audit

Sources: [Homepage](https://sirenaturals.com/) · [Kabila product page](https://sirenaturals.com/products/sire%C2%AE-kabila-power-capsules). Both live pages were inspected in the browser with the requested viewport overrides. Values are rounded CSS pixels. The browser reserved 15 px for the vertical scrollbar. Announcement height varied with the active message (38–51 px). Some homepage collection dimensions shifted as scroll/animation effects settled. Media, header and main content geometry were prioritized over transient total section heights.

| Viewport | Home header | Home hero | First shelf inner width | PDP main image | PDP purchase-column content | PDP thumbnail | PDP Buy Now |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 375 × 667 | 80 | 360 × 360 | 330 | 314 × 320 | 330 | hidden | 330 × 47 |
| 430 × 932 | 80 | 415 × 415 | 385 | 369 × 375 | 385 | hidden | 385 × 47 |
| 768 × 1024 | 97 | 753 × 753 | 653 | 315 × 321 | 277 | 49 × 49 | 277 × 47 |
| 1024 × 768 | 97 | 1009 × 328 | 909 | 488 × 494 | 359 | 72 × 72 | 359 × 47 |
| 1440 × 900 | 97 | 1425 × 463 | 1100 | 593 × 599 | 445 | 93 × 93 | 440 × 47 |
| 1920 × 1080 | 97 | 1905 × 619 | 1100 | 593 × 599 | 445 | 93 × 93 | 440 × 47 |

The reference uses a white-on-green promo carousel (green #59B116), cream header/page (#FDFCF9), leaf green (#8FBB1D) for shelf headings and checkout, olive price text (#6D8925), ink (#1F1F1F), and dark footer (#161921). Body is Arial, 15 px on phone and 16 px desktop. Headings use Helvetica/Arial, shelf headings 30/39 and 40/52, weight 400 computed. PDP title is 30/39 and 40/52, weight 600. Nav labels are 14 px/700. Card titles are 12–13 px/700 and prices 16 px. The observed first desktop image tile is 269 px square, with roughly 8 px between tiles. Quantity is 142 × 47 px. Checkout uses a 9 px radius and 15 px/500 type. Desktop header content caps at 1200 px including 50 px gutters; phone starts at about 15 px. PDP splits about 55/45 at desktop with a 50 px info inset. Thumbnail radius is 25 px. Hero artwork changes from square on phone/tablet to roughly 3.08:1 on desktop. Main product media stays near square.

Homepage sequence: promo announcements, cream header with logo/nav/account/search/cart, art-directed campaign, Ayurvedic Syrups, four icon-led benefit items, split brand editorial with CTA, Joint Care, Joint Health Care, Weight Management, featured product, shoppable vertical video cards, testimonials, accordion FAQ, and footer. The desktop collection view presents tightly spaced square products, sale percentages where applicable, review counts only on rated products and explicit sold-out states. Mobile presents narrower two-up cards. Footer carries brand/contact, nav, social, newsletter, payment and policy area. The live announcement rotates individual offers with previous/next controls.

Kabila sequence: gallery and thumbnails/zoom, vendor/title, quantity, sale price and shipping note, native and app purchase area, trust/delivery strip, benefit icons, product introduction, key benefits, specifications, why choose, share, separate accordion FAQ and footer. This product showed six media items. Ingredients and usage were not separate headings on the inspected page. Reference offers, claims, customer quotes, badges, images and product copy belong to Sire.

## Current design system

Use the supplied Clixson Ayurveda mark with a bright ecommerce palette. Canvas and purchase surfaces are white (#FFFFFF), media wells are light neutral (#F4F6F1), body text is #202820, and the primary commerce green is #256B27 with white text. Dark green #18451D gives headings and campaign copy contrast. Leaf #99CB4A accents campaign graphics and is paired with dark text. Borders are #E0E7DB. Sale markers use #A32C2C. The footer uses #17251D. Editorial and support surfaces use white and light green #EFF6EB in small, purposeful areas. Shopify schemes define the same colors so the theme editor, cart and supporting pages agree.

Use Arial with Helvetica fallbacks for the storefront shell and Open Sans for product, editorial, story and testimonial cards. Desktop section headings are 26-32 px, mobile headings 22-26 px, with left alignment on catalog shelves and centered FAQ headings. Card titles use 14 px semibold. PDP titles use 28-38 px at 1.12 line height, with price and savings on one visual row where space permits. Body is 14-16 px with 1.5 line height. Reset wide letter-spacing on product titles and pricing. Keep primary controls at least 44 px tall, with clear keyboard outlines.

## Layout and merchandising

- Use the supplied close-ups to set the homepage order. The announcement, header and wide campaign lead into the first product grid, then the four shopping information tiles and the split brand story. The remaining collection grids, featured product and shoppable stories follow, then the testimonial marquee, FAQ and dark footer. Use a centered catalog column up to 950 px including gutters, a wider stories and testimonial rail, and an FAQ column up to 664 px. The campaign stages the actual Shopify product photograph against original ivory botanical artwork with live copy. Use a wide image at 990 px and up, and an art-directed crop above the copy on smaller screens.
- The campaign pairs live text with a Shopify product photograph and branded botanical imagery on desktop. Stack the photo and text on phones. Use only Shopify catalog media for actual product cards. The four named collections use a wrapping card grid at 2, 3 and 4 columns with compact gaps. When catalog inventory is sparse, show editable, explicitly labeled editorial cards. Editorial cards may explain a category or link to buying guidance. They carry no invented products, prices, ratings, or purchase buttons. Remove the editorial fillers automatically after a collection's first row fills. Display only the real catalog on product listing pages.
- Catalog shelves and standard two-column collection and search grids use two cards at phone widths, three at 750 px and four by default at 990 px. A lone card stays at the normal column width. Use 12–16 px gaps and 6 px card corners. Cards have a square image, percentage badge where backed by a compare-at price, a title, actual reviews, prices and a full-width Add to cart or Choose options action. Use a secondary photo on hover when available. Keep cards the same height in a shelf and place navigation beside the heading. Reuse the Dawn card snippet on search, collection, homepage and related products and keep native forms and variant selection. Keep the inventory message visible when Shopify can only add part of a requested quantity, and synchronize the drawer and badge with the Shopify cart.
- Trust uses four centered icon tiles and merchant-confirmed shopping information. The stories row accepts real product videos, product photos and editorial features. Original photos can occupy slots while videos are unavailable. Testimonials use pale bordered cards with optional avatars, approved attributions and quotes. Two tracks run in opposite directions when at least four reviews are available, with pause and reduced-motion support. The public page shows a brief empty state until genuine testimonials are added. Use a leaf icon and a 44 px minimum target on the homepage FAQ rows.
- Use a compact, capped PDP purchase grid with a near-square gallery, native image thumbnails and zoom to the left and a bordered white purchase panel to the right. On mobile, gallery and purchase controls stack in that order. On desktop, keep the product media near 520–580 px at large widths, with 28–40 px grid spacing. Use Dawn's variant, quantity, availability, Add to Cart and accelerated checkout controls as rendered by Shopify. Place approved offers and shipping/payment/support information near the purchase buttons. Present product information under the purchase area in a structured layout. Give reviews an app-block section, and show paired products and related products in their own shelves where relevant records exist. Product FAQ blocks accept merchant-managed entries and a few universal shopping questions.
- Use compact white navigation, a green announcement band and a dark footer. Keep editable menus, drop-downs, search and cart. The small-screen drawer highlights the current page and has a utility panel with a login row and configured social links. The announcement band uses regular-weight text, previous and next controls, and a trailing arrow for links. Text underlines appear on hover or keyboard focus. The announcement track is swipeable and pauses on interaction. Carousel controls and animated transitions honor reduced motion. Preserve native checkout anchors, GoKwik extension points, app blocks and app embeds.

## Testimonial component setup

The storefront is a Shopify Liquid theme. The equivalent of the supplied React marquee is `sections/cv-testimonials.liquid` and `snippets/cv-testimonial-card.liquid`. Card styles live in `assets/cv-ayurveda.css`, and the existing motion helper lives in `assets/cv-storefront.js`.

To run the original React code separately, create a Next.js app with TypeScript and Tailwind:

```sh
npx create-next-app@latest clixsonveda-react --ts --tailwind --app
cd clixsonveda-react
npx shadcn@latest init
npx shadcn@latest add card
```

Keep the files under `components/ui` to match the default `@/components/ui` imports. The pasted React code also needs its `marquee-01-utils/marquee.tsx` dependency.
