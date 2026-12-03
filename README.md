# Foodie – Food Delivery App UI

**Lab Assignment 5 – Capstone: Responsive Website Project**
Theme: **Food Delivery App** (HTML5 + CSS3 only, no JavaScript)

## Sections implemented
- Skip link + sticky header with logo, navigation and Login / Sign Up buttons
- Hero with headline, tagline, "Order Now" CTA and location/category search form
- Browse by Category (CSS Grid list)
- Featured Restaurants (`<article>` cards in CSS Grid)
- Popular Menu Items with CSS-only category filter tabs
- Promo Offers
- Customer Testimonials (`<figure>` / `<blockquote>`)
- FAQ accordion (`<details>`) and Sign Up form (`<aside>`)
- Footer with contact links, SVG social icons and copyright

## Layout techniques & breakpoints
- **Flexbox:** header, nav, search bar, tabs, footer. **Grid:** categories, cards, menu, offers, testimonials, hero.
- CSS variables in `:root` for colours, fonts and spacing; rem/%/clamp units.
- Breakpoints: `>=1440px` (large desktop), `<=1024px` (tablet landscape), `<=768px` (tablet/mobile: single column, burger menu, stacked header), `<=480px` (small phones).
- Keyframe animation on hero, `transition: all .25s ease` hover effects, `prefers-reduced-motion` respected.

## Accessibility
Semantic tags, meaningful `alt` text, labels on every form field, `aria-label` on nav toggle, visible focus styles.

## How to run
Open `index.html` in any browser (internet needed only for the Google Font; a system font is used as fallback).
GitHub Pages link (optional): _add here_

## Folder structure
`index.html`, `style.css`, `images/`, `README.md`. Add `screenshot-desktop.png` and `screenshot-mobile.png` before submitting.
