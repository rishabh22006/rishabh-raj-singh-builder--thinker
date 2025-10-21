This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load Plus Jakarta Sans, Bricolage Grotesque, and JetBrains Mono.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Design Tokens

The monopo-inspired theme is driven by CSS custom properties declared in `src/app/globals.css`. Key tokens include:

- `--gradient-canvas`, `--gradient-surface`, `--gradient-accent`, and `--gradient-border` for layered background treatments.
- `--surface-glass` and `--surface-glass-strong` for glass overlays, paired with `--shadow-glass` to reinforce depth.
- `--brand-primary`, `--brand-secondary`, and `--brand-accent` as chromatic anchors, with light/dark surface stacks (`--surface-app`, `--surface-elevated`, `--surface-muted`).
- `--shadow-glow-primary` and `--shadow-glow-accent` to apply luminous accent glows.
- `--font-sans-stack`, `--font-display-stack`, and `--font-mono-stack` to align typography across body copy, headings, and code.

Tailwind inline tokens (e.g., `bg-background`, `text-foreground`, `bg-accent`, `border-border`) resolve to these variables, ensuring light and dark modes remain cohesive. When crafting new UI, prefer these semantic tokens over hard-coded values so gradients, glass, and glow treatments stay consistent.
