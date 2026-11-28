# React Product Cart

A minimal product-menu and cart interface built with React. Users can add predefined products and see their names appear in the cart.

## Tech Stack

React 19, JavaScript, JSX, and Vite 8.

## Features

- Display Pizza, Burger, and Pasta with fixed prices.
- Add products to the cart using button click handlers.
- Render cart entries from React state.

## Run Locally

Use Node.js 22.12+ and npm. From this directory:

```bash
npm install
npm run dev
```

Open the address printed by Vite.

## Checks

```bash
npm run lint
npm run build
```

## Notes

Cart entries are kept in memory only. This example has no removal action, total calculation, persistence, or checkout.
