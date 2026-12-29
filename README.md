# Features Page (Next.js)

A product features and about page in Next.js. The earlier Vite version is in [features](https://github.com/Ashutosh-Neupane/features).

## Features

- `/feature`: grid of product features
- `/about`: about cards and client logos
- Shared header, footer and call to action

## Stack

Next.js 16 (App Router), React 19, Tailwind CSS 4

## Run it locally

You need Node.js 24 (see `.nvmrc`).

```bash
git clone https://github.com/Ashutosh-Neupane/features-nextjs.git
cd features-nextjs
npm install
npm run dev
```

Open <http://localhost:3000>.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Start the dev server |
| `npm run build` | Build for production |
| `npm run start` | Serve the production build |

## Structure

```
src/
├── app/             Routes: /, /about, /feature
└── components/      Header, footer, feature grid, about sections
```
