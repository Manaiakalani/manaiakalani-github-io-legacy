<div align="center">
  <h1>manaiakalani-github-io-legacy</h1>
  <p><strong>⚠️ Legacy snapshot — the previous <code>manaiakalani.github.io</code> portfolio. Not maintained.</strong></p>
  <p>
    <a href="https://manaiakalani.github.io/"><img src="https://img.shields.io/badge/live%20successor-manaiakalani.github.io-5b8dfc" alt="Live successor" /></a>
    <img src="https://img.shields.io/badge/status-legacy%20%2F%20read--only-lightgrey" alt="Status: legacy" />
  </p>
</div>

> **Looking for the live site?** Go to **[manaiakalani.github.io](https://manaiakalani.github.io/)** —
> the current source lives in
> [Manaiakalani/manaiakalani.github.io](https://github.com/Manaiakalani/manaiakalani.github.io)
> (Next.js 15, shadcn/ui, Tailwind CSS). Maximilian's personal site is at
> **[manaiakalani.com](https://manaiakalani.com)**.

This repository is the archived, read-only snapshot of the earlier
`manaiakalani.github.io` personal portfolio — Maximilian Stein's projects and
about pages. It is kept for history and reference only; it receives no new
features, content, or fixes.

## History

- Started as a fork of the [Millennial](https://github.com/LeNPaul/Millennial)
  Jekyll theme by Paul Le (MIT).
- Was later rebuilt as a **Next.js 15** static site with Tailwind CSS and
  exported to plain HTML.
- The live `manaiakalani.github.io` site has since moved to the
  [manaiakalani.github.io repository](https://github.com/Manaiakalani/manaiakalani.github.io).
  This repo preserves the earlier build.

## What's in this branch

The `gh-pages` branch contains **only the prebuilt static export** — there is
no source code or build toolchain here:

```text
index.html        Home page
about/            About page
projects/         Projects page
404.html, 404/    Not-found pages
_next/            Next.js static assets (CSS, JS, fonts)
.nojekyll         Tells GitHub Pages to serve the files as-is
```

Because it is a GitHub Pages branch, GitHub serves the files from this branch
directly. No `npm install` or build step is required or supported here.

## Tech stack (of the preserved build)

- **Framework:** Next.js 15 static export (App Router)
- **Styling:** Tailwind CSS, shadcn/ui-style components
- **Hosting:** GitHub Pages (`gh-pages` branch, `.nojekyll`)
- **Original theme:** [Millennial](https://github.com/LeNPaul/Millennial) (Jekyll, MIT)

## Legacy status

- 🚫 **Do not open PRs or issues against this repo** — changes belong in
  [Manaiakalani/manaiakalani.github.io](https://github.com/Manaiakalani/manaiakalani.github.io).
- 🚫 Not a template or starting point; fork the live repo instead.
- ℹ️ Some links and project details reflect the site as it was at the time of
  the snapshot and may be outdated.

## License and attribution

- Original Millennial theme: MIT © [Paul Le](https://github.com/LeNPaul).
- Site content and design: © Maximilian Stein / Manaiakalani. No standalone
  license file is included in this legacy branch; see the live repo for
  current licensing.

## Links

- **Live successor:** https://manaiakalani.github.io/
- **Successor source:** https://github.com/Manaiakalani/manaiakalani.github.io
- **Personal site:** https://manaiakalani.com
- **Original theme:** https://github.com/LeNPaul/Millennial
