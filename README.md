# Purelane Shopify Theme

A Shopify Dawn theme implementation for the Purelane plant-based homecare brand.

This project converts the provided Purelane homepage prototype into reusable, merchant-editable Shopify sections using real Shopify products and collection data.

## Project

**Role:** AI Product Engineer Assignment  
**Platform:** Shopify  
**Base Theme:** Dawn 16.0.0

## Implemented Sections

1. **Hero** — promotional product states, Shopify product pickers, responsive imagery, CTA buttons, automatic rotation, and reduced-motion support.
2. **Shop / Product Grid** — Shopify collection data, configurable product count, product images, prices, compare-at prices, discount display, badges, and sold-out state.
3. **Best-Selling Combos** — reusable combo blocks, product pickers, configurable pricing/savings, and responsive horizontal rail.
4. **Bundles** — Starter, Most Popular, and Whole Home bundle blocks with editable pricing, benefits, descriptions, and CTA text.
5. **Reviews** — aggregate rating, review count, reusable customer review blocks, and responsive horizontal rail.

## Shopify Products

- Foaming Kitchen Cleaner
- Dishwash Gel
- Tap Cleaner
- Toilet Cleaner
- Floor Cleaner
- Laundry Detergent
- Liquid Handwash
- Washing Machine Cleaner – Advanced Plant Powered Deep Cleaning Formula for Every Wash

A `Purelane Bestsellers` collection was created and used by the product grid.

## Development

The theme was developed locally using Shopify CLI and VS Code.

```bash
shopify theme dev --store=purelane-dev-gsykmbvm.myshopify.com
```

## Custom Sections

```text
sections/
├── purelane-hero.liquid
├── purelane-product-grid.liquid
├── purelane-combos.liquid
├── purelane-bundles.liquid
└── purelane-reviews.liquid
```

The implementation uses Shopify Liquid, section schemas, product objects, collection objects and responsive CSS.

## Merchant Editing

The sections use Shopify section schemas so content can be modified through the Shopify theme editor, including headings, descriptions, products, collections, promotional pricing, bundle information, review content, ratings, and product count.

## Responsive Design

The homepage was tested at 375px, 390px, 768px, and desktop widths.

## Notes

The provided prototype was treated as the visual specification. The implementation was rebuilt around Shopify-native product and collection data instead of treating the original HTML as production-ready Shopify code.

Further improvements could include product-level review metadata, a fully functional bundle builder/cart flow, and additional performance/accessibility refinement.
