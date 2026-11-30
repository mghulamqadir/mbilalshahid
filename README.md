# Bilal Shahid — TikTok Shop Growth & Creator Affiliate Portfolio

Professional portfolio and client inquiry platform for **Bilal Shahid**, a TikTok Shop Growth & Creator Affiliate Specialist serving US and UK consumer brands.

**Live Site:** [https://mbilalshahid.vercel.app](https://mbilalshahid.vercel.app)

## Tech Stack

- **Framework:** Next.js 16 (App Router), React 19, TypeScript
- **Styling:** Tailwind CSS v4 (`@tailwindcss/postcss`)
- **Validation & Email:** Zod + Brevo Transactional Email API (`/api/contact`)
- **Testing & Quality:** Vitest, Playwright, `@axe-core/playwright`, ESLint

## Routes

- `/` — Positioning hero, campaign proof metrics, featured case studies, services & process previews
- `/services` — Three engagement packages, 12-row scope matrix, capabilities, and engagement terms
- `/results` — Filterable archive of 5 TikTok Shop campaign case studies
- `/results/[slug]` — Individual campaign dossiers with Seller Center / Kalodata evidence lightbox
- `/about` — Background, core competencies, career journey, and academic foundation
- `/process` — 5-step Creator Commerce Framework, 30/60/90-day retainer roadmap, and 4–6-week launch timeline
- `/resume` — Web résumé + downloadable PDF (`/docs/bilal-shahid-resume.pdf`)
- `/contact` — Growth audit inquiry form with service preselection and FAQs
- `/privacy` — Data handling & platform independence disclosures

## Local Development

1. Install dependencies:
   ```bash
   npm install
   ```
2. Copy `.env.example` to `.env` and fill in your values:
   ```bash
   cp .env.example .env
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```

## Scripts

- `npm run dev` — Start local Next.js dev server
- `npm run build` — Production build (`next build --webpack`)
- `npm run start` — Serve production build
- `npm run lint` — Run ESLint across the repository
- `npm run typecheck` — Run TypeScript type checking (`tsc --noEmit`)
- `npm test` — Run unit tests (`vitest run`)
- `npm run test:e2e` — Run Playwright end-to-end tests

## License

MIT — see [LICENSE](./LICENSE).
