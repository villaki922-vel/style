# THREADLY — Editorial Apparel E-Commerce Platform (ReactJS)

A ReactJS + Vite + Tailwind CSS storefront implementing the **THREADLY ("Wear Your Story.")** design system and full shopping workflow.

## Pages & Features

- **Homepage (`/`)**: Hero editorial banner, Shop by Category grid, Trending Now, New Arrivals & Best Sellers, End of Season Archive banner, customer testimonials, and newsletter signup.
- **Collections (`/men`, `/women`, `/unisex`)**: Interactive category pill filters, live search filtering, sorting (Popularity, Price Low-High, Price High-Low, Newest), and Quick View modal with size selection.
- **Product Details (`/product/:slug`)**: Multi-image thumbnail gallery, color swatches, size selector (`XS`–`XXL`), Size Guide modal, quantity stepper, PIN code delivery checker, specifications accordion, and Complete the Look grid.
- **Shopping Bag (`/cart`)**: Persistent cart state (`localStorage`), item quantity steppers, item removal, promo code support (`THREAD10`, `WELCOME15`, `SAVE20`), and automatic free shipping calculation above ₹999.
- **Checkout (`/checkout`)**: Delivery address form, conditional payment method fields (UPI, Credit/Debit Card, Cash on Delivery), live order summary, and order confirmation state.
- **Saved Wishlist (`/wishlist`)**: Persistent saved styles with one-click Move to Cart, remove, and Clear All actions.
- **Account (`/auth`)**: Split-screen Sign In / Create Account tabs with password visibility toggle and simulated session state.

## Running Locally

### Option 1: Instant Browser Preview (No Node.js required)

Open [preview.html](./preview.html) directly in Chrome, Edge, or Firefox to run the full ReactJS storefront without a build step.

### Option 2: Vite + React Development Server

> Requires Node.js (v18+ recommended) and npm.

```bash
npm install
npm run dev
```

To build for production:

```bash
npm run build
npm run preview
```
