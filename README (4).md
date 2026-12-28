# E-commerce app — web demo

A web version of my Flutter **E-commerce app**: product listing with filters and sorting, a product page with sizes and colours, a cart with promo codes, and a checked-out order.

**Live demo:** https://fatmahadad.github.io/ecommerce-app/

## What it does

- Twelve products across women, men, bags, accessories and shoes
- Search, category filter, maximum price slider and sorting by price or rating
- Product page with size availability per size, colour choice, quantity capped by stock, and a sold-out state
- Cart with quantity changes, removal, a subtotal, shipping (free over 1,000 EGP) and the promo codes `SAVE10` and `FREESHIP`
- Checkout with Egyptian mobile and address validation, then an order number and a saved order in the history
- Cart and orders are kept in the browser

## How it is built

Plain HTML, CSS and JavaScript in one file. Products, stock per size and colours are a JavaScript array; the cart, the promo code and the orders live in `localStorage`.

## Run it

Open `index.html` in a browser.

## Note

Products, prices and stock are sample data written for this demo. No card is asked for and no payment is taken. This is the web demo of the Flutter app of the same name, built as a portfolio sample.
