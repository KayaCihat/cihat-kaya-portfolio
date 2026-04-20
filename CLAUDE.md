# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

Package manager: **pnpm** (pinned to `pnpm@10.4.1` via `packageManager` in `package.json`). Use pnpm, not npm or yarn.

- `pnpm install` — install dependencies
- `pnpm dev` — start the Vite dev server with HMR
- `pnpm build` — production build to `dist/`
- `pnpm preview` — serve the built `dist/` locally
- `pnpm lint` — run ESLint on the whole repo

There is no test runner configured — no Jest/Vitest, no test files. Do not invent a test command.

## Architecture

This is a **single-page personal portfolio site** for Cihat Kaya (founder of Glodinas Finance B.V.). It is intentionally small: there is no router, no API layer, no state management, no backend.

- **Build stack:** Vite 6 + React 19 + Tailwind CSS v4 (via `@tailwindcss/vite`, no `tailwind.config.js` — theme is configured inline in `src/App.css` using `@theme` and CSS variables in `:root` / `.dark`).
- **Entry chain:** `index.html` → `src/main.jsx` (mounts `<App />` in `StrictMode`) → `src/App.jsx`.
- **All page content lives in `src/App.jsx`** as one ~450-line component. Sections (`hero`, `about`, `expertise`, `case-studies`, `experience`, `testimonials`, `contact`) are inline JSX with hard-coded copy and data arrays (`testimonials`, `caseStudies`). Navigation is anchor scrolling via `scrollToSection` using `element.scrollIntoView`. When asked to "add a section" or "edit content," edit `App.jsx` directly — do not split into separate components unless explicitly asked.
- **`index.html`** carries the SEO surface area: title/meta/OG/Twitter tags and a JSON-LD `Person` schema. Update it when changing the site's name, description, or canonical URL.
- **Static assets** (headshot, logos, dashboards, CV PDF, social-share image) live in `public/` and are referenced by absolute paths like `/cihat-headshot.webp` and `/cv-cihat-kaya.pdf`. Both `.jpg/.png` and `.webp` versions exist for several assets — the JSX currently uses the `.webp` variants.

## Conventions

- **JS, not TS.** Source files are `.jsx` / `.js`. `components.json` has `"tsx": false` — keep new shadcn components as JSX. A minimal `jsconfig.json` exists only to wire the `@/*` path alias for editors.
- **Path alias `@` → `src/`** is configured in both `vite.config.js` and `jsconfig.json`. Imports like `@/components/ui/button.jsx` and `@/lib/utils` are the norm. Note that imports include the `.jsx` extension (e.g. `@/components/ui/card.jsx`) — match this style.
- **UI components are shadcn/ui** (style: `new-york`, baseColor: `neutral`, icon library: `lucide`). All ~46 primitives are pre-generated in `src/components/ui/`. To add a new one, use the shadcn CLI (it will write into `src/components/ui/` and use the `cn` helper from `@/lib/utils`). Do not hand-write Radix wrappers from scratch.
- **`cn(...)`** in `src/lib/utils.js` (`twMerge(clsx(...))`) is the standard pattern for conditional/merged Tailwind classes.
- **Theming:** colors are CSS custom properties (oklch) defined in `src/App.css`. Dark mode uses the `.dark` class variant (`@custom-variant dark (&:is(.dark *))`), but no theme toggle is wired up in `App.jsx` today. `next-themes` is installed but unused.
- **ESLint** (`eslint.config.js`, flat config) enables `react-hooks/recommended` and `react-refresh/only-export-components`. The `no-unused-vars` rule ignores identifiers matching `^[A-Z_]` so unused PascalCase imports (e.g. shadcn re-exports, lucide icons staged for use) won't fail lint.
- **Many dependencies are installed but unused** in `App.jsx` (e.g. `react-router-dom`, `react-hook-form`, `zod`, `framer-motion`, `recharts`, `date-fns`, most Radix primitives via shadcn). Don't assume a feature is wired up just because the package is in `package.json` — grep `src/` first.

## Git workflow

Active development branch for this work: `claude/add-claude-documentation-gZygQ`. Push with `git push -u origin <branch>`. Do not open a PR unless explicitly asked.
