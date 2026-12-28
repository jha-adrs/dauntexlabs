# dauntexlabs

[![CI](https://github.com/jha-adrs/dauntexlabs/actions/workflows/ci.yml/badge.svg)](https://github.com/jha-adrs/dauntexlabs/actions/workflows/ci.yml)

**Live: [dauntexlabs.com](https://dauntexlabs.com)**

140+ free developer and everyday tools, designed to run entirely in your browser. No sign-up and no application backend.

![dauntexlabs](public/og.png)

## What's in it

- **Developer:** JSON, CSV, JWT, hashing, AES and PGP encryption, cron, QR codes
- **PDF and image:** merge, split and organise PDFs; compress, resize and convert images
- **Aviation and India:** METAR decoding, legacy Hindi font conversion, lakh/crore formats, exam photo sizing
- **Conversions:** about 315 generated pages for units, number bases and image formats

## How it works

- **One registry drives the site.** `lib/tools.ts` generates every tool page, search, the sitemap and `robots.txt`.
- **Static export.** Next.js 15 builds one HTML file per route, so each tool is indexable without a server.
- **Tools load on demand.** Each tool is a separate client-side chunk, and heavy libraries (`openpgp`, `pdf-lib`) load only when used.
- **Privacy is tested.** A source scan rejects network calls in tool code, a CSP limits where the page can connect, and browser tests type a marker string into tools and check that it never appears in a request, URL or storage.

## Tests

About 2,300 Vitest tests cover tool behaviour, including AES and PGP round trips. Playwright runs the image tools in real Chromium and checks the bytes of the downloaded files.

## Run it

Needs Node.js 20.

```bash
npm install
npm run dev      # http://localhost:3000
npm run verify   # typecheck, unit tests and build
npm run e2e      # browser tests (run `npm run e2e:install` once first)
```

Built with Next.js 15, React 18, TypeScript, Tailwind CSS v4, Vitest and Playwright. Architecture notes are in [CLAUDE.md](CLAUDE.md).
