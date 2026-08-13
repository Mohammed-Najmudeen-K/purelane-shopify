# Purelane Shopify - Build Notes

## 1. Overview

The provided Purelane homepage HTML prototype was used as the visual reference for the Shopify implementation.

The objective was to reproduce the priority homepage sections while converting the prototype into reusable Shopify sections that work with real Shopify products and can be edited through the Shopify theme editor.

The implementation was built on Shopify Dawn 16.0.0.

## 2. Prototype Issues Identified

### Static product/content data

The prototype contains product names, prices, promotional information and review content directly in the HTML. The Shopify implementation uses Shopify product and collection objects where appropriate.

### Prototype-specific product artwork

The prototype contained product artwork using CSS variables and embedded/base64 SVG assets. Instead of carrying that architecture directly into Shopify, the development store was populated with Shopify products and product images.

### Static product grid

The prototype's product cards were static. The Shopify implementation uses a configurable collection so merchants can change the products displayed without modifying Liquid code.

### Static promotional sections

The prototype's hero, combo and bundle content was converted into Shopify section blocks and settings where appropriate.

### Static reviews

The prototype contained fixed review cards. The Shopify review section was converted into reusable review blocks so review text, customer name and product/category information can be edited through the theme editor.

## 3. Implementation

### Hero

Implemented with heading, description, CTAs, product pickers, promotional pricing, compare-at pricing, savings information, product images, responsive layout, automatic slide rotation, and reduced-motion handling.

Three promotional states were configured:

- Single bottle
- Any 2 products
- Any 3 products

Promotional prices are controlled through section settings rather than modifying the actual Shopify product price.

### Shop / Product Grid

Implemented using a Shopify collection with support for collection selection, product count, product image, title, rating, review count, price, compare-at price, discount calculation, badges, and sold-out state.

The grid uses four columns on desktop and two columns on mobile.

### Best-Selling Combos

Implemented as reusable combo blocks. Each combo supports multiple Shopify product selections and editable title, product count, price, original price, savings, and product selections.

### Bundles

Implemented as three reusable bundle blocks:

- Starter
- Most Popular
- Whole Home

Each supports editable title, product count, price, original price, savings, benefits, description, and CTA text.

### Reviews

Implemented as reusable review blocks with aggregate rating, review count, heading, subtitle, customer review cards, customer name, product/category reference, and footer text.

## 4. Shopify Data

Eight Purelane products were created in the development store:

1. Foaming Kitchen Cleaner
2. Dishwash Gel
3. Tap Cleaner
4. Toilet Cleaner
5. Floor Cleaner
6. Laundry Detergent
7. Liquid Handwash
8. Washing Machine Cleaner – Advanced Plant Powered Deep Cleaning Formula for Every Wash

A `Purelane Bestsellers` collection was created and populated with the Purelane products.

## 5. Why These Changes Were Made

The goal was to preserve the visual direction of the prototype while making the implementation compatible with Shopify's content model.

Key changes:

- Static product markup → Shopify product objects
- Static collection → Shopify collection selector
- Hardcoded product cards → Liquid product loop
- Static promotional cards → reusable section blocks
- Static review markup → editable review blocks
- Prototype artwork references → Shopify product images
- Fixed layouts → responsive Shopify sections

## 6. Responsive Implementation

Testing was performed at 375px, 390px, 768px, and desktop widths, with attention to hero positioning, product sizing, grid columns, horizontal rails, bundle layout, review rail, text wrapping, and page overflow.

## 7. Theme Editor Testing

The implemented sections were added to the Shopify Dawn theme and tested through the Shopify theme editor to verify that section content remains editable.

## 8. Accessibility / UX Considerations

The implementation includes responsive layouts and reduced-motion handling for the hero rotation.

Further work could include a deeper keyboard-navigation audit, screen-reader testing, and a complete focus-state review across every interactive element.

## 9. Performance Considerations

The implementation avoids reproducing the prototype's large embedded product-artwork approach and uses Shopify-hosted product images instead.

The theme is based on Dawn, providing an established Shopify theme foundation.

Further optimization could include a detailed Lighthouse/Core Web Vitals pass and additional image-loading optimization.

## 10. What I Would Improve With More Time

1. Implement product-level review rating and review-count metafields.
2. Build a fully functional bundle picker connected to the Shopify cart.
3. Perform a complete Lighthouse/Core Web Vitals audit.
4. Perform a full keyboard and screen-reader accessibility audit.
5. Refine product-card visual details against the prototype at additional breakpoints.
6. Add more Shopify-native merchandising controls to combo and bundle sections.
7. Extend the implementation to the remaining homepage sections outside the five priority sections.
