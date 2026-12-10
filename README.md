# Lab: Building a Dynamic Shopping App with React Hooks

A React + Vite shopping app built with `useState`. This follows the
`react-hooks-state-lab` starter and passes its Jest/Testing Library suite used
by CodeGrade.

## Features

- **Dark mode toggle** — the button text switches between **“Toggle Dark Mode”**
  and **“Toggle Light Mode”**, and the page theme changes with it.
- **Add to cart** — every product has an **Add to Cart** button. Added items
  appear in the cart with a message such as **“Apple is in your cart.”**
- **Category filter** — the dropdown filters products by category. When nothing
  matches, the app displays **“No products available in this category.”**
- **Cart total (bonus)** — the cart shows how many items have been added.

## Component tree

```text
App
├── DarkModeToggle
├── ProductList
│   ├── ProductCard (Apple)
│   └── ProductCard (Milk)
└── Cart
```

## State design

| State               | Where   | Purpose                              |
| ------------------- | ------- | ------------------------------------ |
| `isDarkMode`        | `App`   | Switches the light/dark theme        |
| `cartItems`         | `App`   | Stores the products added to cart    |
| `selectedCategory`  | `App`   | Filters the visible products         |

`App` passes callbacks (`onToggle`, `onAddToCart`) down to the child components,
so the child components stay presentational and the shared state has one source
of truth.

## Sample data

`src/components/ProductList.jsx` exports `sampleProducts`:

```js
{ id: 1, name: "Apple", price: "$1.00", category: "Fruits", inStock: true },
{ id: 2, name: "Milk",  price: "$2.50", category: "Dairy",  inStock: false }
```

## Getting started

```bash
npm install
npm run dev
```

Open the local URL printed by Vite.

## Tests

```bash
npm test
```

The suite covers dark mode toggling, category filtering, the empty-filter
message, and adding items to the cart.

## Build

```bash
npm run build
```
