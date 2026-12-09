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
