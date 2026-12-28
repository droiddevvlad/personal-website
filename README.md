# Vladyslav Sipakov · Android Software Engineer

A bilingual résumé and IT services website built with Astro and TypeScript. Each language has its own static page. Ukrainian is served at `/` and English at `/en/`.

The site includes a professional timeline, project links, a research publication, a downloadable résumé and contact links. The browser remembers the selected theme. Fonts, icons and the portrait are served locally.

## Local development

Use Node.js 22.22.1 (pinned in `.nvmrc`) and npm 10. If you use nvm, run `nvm install` in the project root first.

```sh
npm ci
npm run dev
```

Open [localhost:4321](http://localhost:4321/). To preview the production build, run the following commands.

```sh
npm run build
npm run preview
```

## Deploy to Cloudflare Pages

Connect the GitHub repository to a Pages project and use these [build settings](https://developers.cloudflare.com/pages/configuration/build-configuration/).

| Setting | Value |
| --- | --- |
| Production branch | `main` |
| Root directory | Repository root |
| Build command | `npm run build` |
| Output directory | `dist` |

Set the production environment variable `SITE_URL` to the permanent HTTPS origin of the site. This sets canonical URLs, alternate language links and the Open Graph image URL. If omitted, the build uses `CF_PAGES_URL` when available. Update `SITE_URL` and redeploy when switching to a custom domain.

For a manual deployment, set `SITE_URL` in a local `.env` file, run `npm run build` and upload `dist/` using Pages Direct Upload.

## Content and assets

- Edit both translations, experience, services and links in `src/Resume.astro`.
- Adjust the layout and themes in `src/style.css`.
- Replace `public/Vlad_Sipakov_CV_Resume_new.pdf` to update the download. The page text is maintained separately.
- The Manrope font license is included in `public/Manrope-LICENSE.txt`.
