# Joy Debnath — Portfolio

Personal portfolio website built with Next.js, showcasing projects, skills, reviews, and education — with animated stats, marquee-style sections, and a clean component-based layout.

## Features

- Hero section with avatar and intro
- **Projects** grid (data-driven from `src/libs/projects.ts`)
- **Skills**, **Reviews**, and **Education** sections
- Animated counters (Stats) and scrolling marquee
- Navbar/Footer shared layout

## Content — make it yours

All text content is centralized in `src/libs/`:

```
src/libs/
  about.ts       About / intro content
  projects.ts    Portfolio projects
  skills.ts      Skills list
  reviews.ts     Testimonials
  education.ts   Education history
  navlinks.ts    Navigation links
```

Edit those files to update the site — no need to touch components.

## Tech stack

Next.js 16 · React 19 · TypeScript · Tailwind CSS 4 · Radix UI · Lucide icons · Framer Motion-style animations (`tw-animate-css`)

## Getting started

```bash
npm install
npm run dev        # http://localhost:3000
```

Production: `npm run build && npm start`. Lint: `npm run lint`.

## License

Private project — all rights reserved.
