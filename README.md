# Lantern & Ash

A dark, photo-led landing page for a Chinese restaurant.

**[Live demo](https://tokirestaurant.vercel.app/)**

> Concept demo. Lantern & Ash is fictional, and the reviews and contact details are placeholders.

![Home page of the Lantern & Ash demo](docs/home.jpg)

## Features

- Navigation bar that turns solid on scroll, with an animated mobile menu
- Staggered scroll-in animations with Framer Motion
- Signature dishes, service options, reviews, gallery, FAQ accordion and location sections
- Restaurant content kept in one `BUSINESS` object, so most text changes happen in one place

## Built with

Next.js 16 (App Router), React 19, TypeScript, Tailwind CSS 4, Framer Motion, Lucide icons

## Where things are

| File | What it holds |
|---|---|
| `app/page.tsx` | The `BUSINESS` content object, small shared components and the page sections |
| `app/layout.tsx` | Fonts and page metadata |

## Run it locally

Needs Node.js 20.9 or newer.

```bash
git clone https://github.com/temoO-99/yu-by-toki-website.git
cd yu-by-toki-website
npm install
npm run dev
```

Then open http://localhost:3000. Use `npm run build` and `npm start` for a production build.

---

Built by [Hatem Mohamed](https://github.com/temoO-99) · [LinkedIn](https://www.linkedin.com/in/hatem-mohamed-4b5785175)
