# FreshDrop — 10-Minute Grocery Delivery + AI Recipe-to-Cart

Built for the **LevelX AI Workshop (Reverse Engineer Anything)** project challenge.

## Features
- **42 Sample Products** across **8 Categories** with pack sizes, MRP vs. selling price, and live dark-store stock limits.
- **Instant Live Search** (`<search>`) that filters products on every keystroke across names, sizes, descriptions, and tags.
- **Product Detail Modal** with discount percentage, stock status, quantity stepper, and similar products.
- **Slide-over Cart Drawer** with stock-capped quantity controls, delivery charge (`₹25`, free above `₹299`), handling fee (`₹5`), and MRP savings.
- **Checkout & Live Order Tracker** with accessible address/payment form and simulated 4-stage 10-minute delivery timeline.
- **AI Recipe to Cart**: Enter any dish and number of people (e.g. *"Paneer butter masala for 4 people"*), and FreshDrop AI picks the matching ingredients from the 42-product catalog, scales quantities for the servings, and adds them to your cart. Works out-of-the-box with the built-in Smart Recipe AI, or optionally with a Google Gemini API key (`VITE_GEMINI_API_KEY` or entered in the UI).

## Run Locally
```bash
npm install
npm run dev
```
