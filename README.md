# Shopping Cart

A React-based e-commerce interface that explores product discovery and shopping cart interactions using the Mercado Livre (Mercado Libre) product search API. The project demonstrates asynchronous data fetching, shared application state, reusable components and dynamic price calculations.

## Features

- Product listing and keyword search through the Brazilian marketplace API endpoint.
- Loading indicator during product requests.
- Product cards with images, titles and prices.
- Add and remove products from the shopping cart.
- Toggleable cart panel with a dynamic item count.
- Automatic total calculation and Brazilian real (BRL) currency formatting.

The interface is primarily in Brazilian Portuguese. This is a front-end portfolio project, not a complete online store or payment system.

## Tech stack

| Technology | Purpose |
| --- | --- |
| React 18 | Component-based user interface |
| JavaScript (ES6+) | Application logic, async/await and array operations |
| React Context API | Shared product, cart and loading state |
| Fetch API | HTTP requests to the product search endpoint |
| HTML & CSS | Interface structure and styling |
| React Icons | Interface icons |
| Create React App | Original development and build tooling |

## Getting started

Install Node.js and npm, using a version compatible with the project's original Create React App tooling. Then run:

```bash
git clone https://github.com/Tavares-Patrick/shopping-cart-main.git
cd shopping-cart-main
npm ci
npm start
```

Open [http://localhost:3000](http://localhost:3000). Product loading depends on the availability and access requirements of the external API. The original implementation sends requests directly from the browser, without an authentication flow.

### Available scripts

| Command | Description |
| --- | --- |
| `npm start` | Start the development server |
| `npm run build` | Create a production build |
| `npm test` | Start the configured test runner |

## Architecture

```text
src/
├── App.jsx
├── api/
│   └── fetchProducts.js
├── components/
│   ├── Header/
│   ├── SearchBar/
│   ├── Products/
│   ├── ProductCard/
│   ├── Cart/
│   ├── CartButton/
│   ├── CartItem/
│   └── Loading/
├── context/
│   └── Provider.jsx
└── utils/
    └── formatCurrency.js
```

The context provider shares product results, cart items, loading state and cart visibility across components. The API module isolates the product request, while the cart derives its total from the items in state.

## Current limitations and future improvements

- Verify compatibility with the marketplace's current API access requirements. Product search is not guaranteed to work with the original endpoint.
- Add error handling and empty states for failed or empty product searches.
- Improve quantity tracking and duplicate-item removal behavior.
- Persist cart contents across browser reloads and improve accessibility of icon-only controls.
- Consider modernizing the original build tooling and add meaningful automated tests for cart and search behavior.
- Add verified screenshots and a live demo link.

## Author

**Patrick Tavares** — Front-End Developer

[GitHub](https://github.com/Tavares-Patrick) · [LinkedIn](https://www.linkedin.com/in/patrick-tavares-62046a160/) · [Portfolio / TwoT](https://twot.com.br/)
