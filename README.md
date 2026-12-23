# dummy-vintage-estore

A small vintage clothing shop page with a product list and a cart, reworking a templated storefront with React context and `useReducer` for the state, without Redux.

Built with React 19, Vite 8 and plain CSS. Linted with ESLint 10.

## How to run it

You need Node 24 (22.13 or later in the 22 line works too).

```sh
git clone https://github.com/NigelMarshal/dummy-vintage-estore.git
cd dummy-vintage-estore
npm install
npm run dev
```

The page opens on http://localhost:5173.

| Command | What it does |
| --- | --- |
| `npm run dev` | start the dev server |
| `npm run build` | build into `dist` |
| `npm run preview` | serve the build on http://localhost:4173 |
| `npm run lint` | check the code with ESLint |

There are no tests, and no keys or `.env` file are needed.
