# zoltan-toth

My personal website, built with [Astro](https://astro.build) and written in English, German, French, Hungarian and Romanian.

**Live site:** https://tothzola.github.io/zoltan-toth

## Run it

You need Node.js 24.

```bash
npm install
```

```bash
npm run dev
```

The terminal shows the address, usually http://localhost:4321/zoltan-toth.

`npm run build` checks the types and builds the site into `dist/`.

## Where to change things

| What | Where |
|---|---|
| Text, one file per language | `src/i18n/` |
| Projects | `src/data/projects.ts` |
| Career timeline | `src/data/timeline.ts` |
| Technologies | `src/data/technologies.ts` |
| Links and photo | `src/data/site.ts` |
| Page sections | `src/components/` |
| Styles | `src/styles/` |

A new text must exist in all five languages, or the build fails.

## Publishing

A merge to `main` builds the site. Publishing then waits for approval in the **github-pages** environment, under **Actions**.
