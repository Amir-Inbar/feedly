# Feedly

[![CI](https://github.com/Amir-Inbar/feedly/actions/workflows/ci.yml/badge.svg)](https://github.com/Amir-Inbar/feedly/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)

A social-feed UI with infinite scrolling, likes and view (impression) tracking,
built as a frontend take-home exercise against a provided feed API.

![Feedly screenshot](https://github.com/user-attachments/assets/34a34e27-de91-489e-a0ca-8f3d5a691689)

## What it does

- **Infinite scroll:** loads 6 posts per page from `hw/feed.json?skip=&limit=`,
  with a 1000 ms debounce on page changes so fast scrolling doesn't flood the API.
- **Posts:** author header, text, image grid, and like/comment counts.
- **Likes:** toggling a like updates the icon and the like count right away
  (client-side state in a Zustand store).
- **Impression tracking:** an `IntersectionObserver` (50% visibility) sends one
  request per post as it comes into view.

## How it's built

| Concern | Choice |
|---|---|
| Data fetching and caching | RTK Query (`src/store/api/feedApi.ts`) |
| Local UI state (posts, likes) | Zustand (`src/store/actions/feed.ts`) |
| Paging | `useInfiniteScroll` hook + `react-infinite-scroll-component` |
| View tracking | `IntersectionObserver` in `Feed.tsx` |
| UI | React 18, TypeScript, Tailwind CSS, Framer Motion, Iconify |
| Tooling | Vite, ESLint, Prettier, pnpm |

## Run locally

```bash
pnpm install
echo "VITE_API_HOST=<feed API base URL>" > .env
pnpm dev            # http://localhost:3000
```

Other scripts: `pnpm lint`, `pnpm typecheck`, `pnpm build`, `pnpm preview`.

The app needs the exercise's feed API at `VITE_API_HOST`. It doesn't include a
backend or mock data.

## License

[MIT](LICENSE)
