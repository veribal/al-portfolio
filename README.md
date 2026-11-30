# Alberry Jed Rivera — Portfolio

Personal portfolio site: web development, data analysis and digital marketing work.

Built with [Astro](https://astro.build) and Tailwind CSS 4, deployed on Netlify. The contact form uses Netlify Forms.

## Structure

- `src/pages/index.astro` — the single page and all its sections
- `src/layouts/Layout.astro` — page shell, meta tags, fonts, icons
- `src/components/SkillsGrid.astro` — skills icons (magnify on desktop, marquee on mobile)
- `src/assets/photos/` — profile photo (resized automatically at build)
- `public/` — résumé PDF, brand logos, icons

## Commands

| Command           | Action                                 |
| :---------------- | :------------------------------------- |
| `npm install`     | Install dependencies                   |
| `npm run dev`     | Start dev server at `localhost:4321`   |
| `npm run build`   | Build the site to `./dist/`            |
| `npm run preview` | Preview the build locally              |
