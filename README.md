# Rupali Bodkhe — Academic Portfolio

A responsive personal academic portfolio built with **Next.js App Router**, React, TypeScript, and custom CSS. The presentation is designed to highlight teaching, research interests, thesis-related work, education, and faculty development.

## Requirements

- Node.js 20.9 or newer
- npm

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:3000 in your browser.

For a production build:

```bash
npm run build
npm run start
```

## Personalise the content

Most profile information is centralised in `src/data/profile.ts`. Update the name, designation, institution, email, LinkedIn URL, education, teaching subjects, research interests, and development programmes there.

### Add your thesis details

The **Thesis Showcase** card is intentionally a placeholder because no thesis title, abstract, methodology, findings, or document link were provided. Update the placeholder in `src/app/page.tsx` with your actual thesis information before publishing. Do not present proposed or incomplete work as completed research.

### Add a photograph or CV

Place your professional photograph in `public/` and add it to the hero/profile area in `src/app/page.tsx`. Add a CV PDF to `public/` and create a link to it when you have a final version ready.

## Notes

- The page uses a Google Fonts import for DM Sans and Playfair Display. If you prefer a fully offline site, remove the `@import` line from `src/app/globals.css`; system fallback fonts are included.
- The email links use `mailto:` and open the visitor's default email application.
