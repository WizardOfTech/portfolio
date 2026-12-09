# Gavin Lee Portfolio

A Hugo portfolio website using the existing Hyde theme and Vercel deployment configuration.

## Run locally

1. Install Hugo (extended version recommended).
2. Open a terminal in this folder.
3. Run `hugo server`.
4. Open the local URL printed by Hugo (usually http://localhost:1313).

## Publish changes

The repository included in the supplied archive points to `https://github.com/WizardOfTech/portfolio.git`. The existing Vercel configuration builds with `hugo --gc --minify` and publishes the `public` directory.

After reviewing changes locally:

```bash
git add .
git commit -m "Build out portfolio website"
git push origin main
```

Vercel should deploy the pushed commit automatically if the GitHub repository remains connected to the project.

## Before publishing publicly

- Add the phone number and email address you want recruiters to see, if desired.
- Confirm that your GitHub profile URL is correct.
- Review each project page and add accurate implementation details, screenshots, repository links, and demo links where available.
- Confirm that the project descriptions accurately reflect your personal contribution, especially for team hackathons.

## Main content locations

- `layouts/index.html` — homepage structure and project/experience/skills sections.
- `layouts/partials/sidebar.html` — top navigation.
- `assets/css/custom.css` — responsive visual styling.
- `content/projects/` — individual project overview pages.
- `content/about/_index.md` — About page copy.

## Recent layout notes

- The portfolio uses a custom header and page layouts on top of the Hyde Hugo theme.
- Custom CSS is served from `static/css/custom.css` (the source copy is also kept in `assets/css/custom.css`).
- External Markdown links open in a new tab with `noopener noreferrer`.
- There is intentionally no Posts navigation item. Add a `content/posts/` section only if you decide to publish blog articles; project write-ups belong in `content/projects/`.
