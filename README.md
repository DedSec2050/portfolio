# Marsal Soren — Portfolio

A responsive, recruiter-focused portfolio built with Vue 3, TypeScript, and Vite.

## Run locally

```sh
pnpm install
pnpm dev
```

## Update your portfolio

Profile details, project links, experience, skills, achievements, and education are
defined in `src/App.vue`. Keep the downloadable resume in `public/resume.txt` in
sync with those details.

To use a PDF instead, add it under `public/` and update the Download Resume link
in `src/App.vue`. Update the page title and description in `index.html` when
changing the portfolio owner.

Project architecture thumbnails are built into the Vue template, so no image
assets are required.

## Build

```sh
pnpm build
```
