# Next.js Starter Kit

A **production-ready** Next.js starter template with everything you need to build modern web applications.

[![Next.js](https://img.shields.io/badge/Next.js-15-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178C6?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green?style=flat-square)](https://github.com/AliMahmoudDev/nextjs-starter-kit/blob/main/LICENSE)

## Features

- **Next.js 15** — App Router, Server Components, Streaming
- **TypeScript** — Strict mode enabled, path aliases (`@/`)
- **Tailwind CSS 4** — Utility-first CSS with dark mode support
- **ESLint 9** — Flat config with Next.js + TypeScript + Prettier
- **Prettier** — Consistent code formatting
- **Husky + lint-staged** — Pre-commit hooks for code quality
- **Dark mode** — System preference detection built-in

## Getting Started

```bash
# Clone the repo
git clone https://github.com/AliMahmoudDev/nextjs-starter-kit.git my-app
cd my-app

# Install dependencies
npm install

# Set up Husky hooks
npm run prepare

# Start dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to see the app.

## Project Structure

```
src/
├── app/
│   ├── globals.css      # Tailwind + CSS variables
│   ├── layout.tsx       # Root layout with metadata
│   └── page.tsx         # Home page
├── components/          # Shared UI components (add yours here)
└── lib/                 # Utilities and helpers (add yours here)
```

## Scripts

| Script | Description |
|--------|-------------|
| `npm run dev` | Start development server |
| `npm run build` | Create production build |
| `npm run start` | Start production server |
| `npm run lint` | Run ESLint |
| `npm run format` | Format code with Prettier |
| `npm run format:check` | Check formatting without writing |

## Adding Components

Create new components in `src/components/`:

```tsx
// src/components/Button.tsx
export function Button({ children }: { children: React.ReactNode }) {
  return (
    <button className="rounded-lg bg-black px-4 py-2 text-white hover:bg-gray-800">
      {children}
    </button>
  );
}
```

Import using the `@/` alias:

```tsx
import { Button } from "@/components/Button";
```

## Deployment

### Vercel (Recommended)

1. Push your repo to GitHub
2. Import it on [vercel.com](https://vercel.com)
3. Deploy — that's it!

### Other Platforms

```bash
npm run build
# Deploy the .next folder to your hosting provider
```

## Customization

### Environment Variables

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

### Theming

Edit `src/app/globals.css` to customize colors and the dark mode palette.

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feat/my-feature`)
3. Commit your changes (`git commit -m 'feat: add my feature'`)
4. Push to the branch (`git push origin feat/my-feature`)
5. Open a Pull Request

## License

[MIT](./LICENSE) — Made with ❤️ by [Ali Mahmoud](https://github.com/AliMahmoudDev)
