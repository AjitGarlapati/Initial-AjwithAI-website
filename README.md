# AjwithAI Website

This repository contains the live-ready version of the **AjwithAI** website. It is a lightweight static site built with plain HTML, CSS, and JavaScript so it can be deployed at zero cost.

## Project Goals

- Create a professional company-style website under the name `AjwithAI`
- Position the business as a GenAI consulting firm with services in consulting, products, and research
- Keep the code easy to understand and edit
- Store everything in GitHub
- Deploy the site live with little or no hosting cost
- Document the project so future updates are straightforward

## Tech Stack

- `index.html` for page structure
- `styles.css` for styling and responsive layout
- `script.js` for navigation and scroll reveal interactions
- `GitHub` for version control
- `GitHub Pages` for free static hosting

## Local Preview

Because this is a static site, you can preview it in any browser:

1. Open `C:\Users\ajith\Documents\New project\index.html` directly in a browser

For a local server option, if Python is installed:

1. Open a terminal in `C:\Users\ajith\Documents\New project`
2. Run `python -m http.server 8000`
3. Visit `http://localhost:8000`

## Recommended GitHub Setup

1. Create a new GitHub repository such as `ajwithai-website`
2. Run these commands in `C:\Users\ajith\Documents\New project`:

```powershell
git add .
git commit -m "Initial AjwithAI website"
git branch -M main
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/ajwithai-website.git
git push -u origin main
```

If you already created the remote and need to update it:

```powershell
git remote set-url origin https://github.com/YOUR_GITHUB_USERNAME/ajwithai-website.git
git push -u origin main
```

## Deploy on GitHub Pages

### Option 1: Deploy from the `main` branch root

1. Push the code to GitHub
2. Open the repository on GitHub
3. Go to `Settings > Pages`
4. Under `Build and deployment`, choose:
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/ (root)`
5. Save the settings
6. Wait a few minutes for the site to publish

Your site URL will typically look like:

`https://your-github-username.github.io/ajwithai-website/`

## Deployment Recommendation

As of March 15, 2026, GitHub Pages is the best fit for this project because:

- It is free
- It works very well for static business websites
- GitHub documents a soft bandwidth limit of 100 GB per month, which is far above a site expecting around 200 visits
- It keeps the workflow simple because code and hosting are connected in the same platform

Vercel and Netlify also have free tiers, but for this website GitHub Pages is the simplest zero-cost option.

Sources:

- [GitHub Pages limits](https://docs.github.com/en/pages/getting-started-with-github-pages/github-pages-limits)
- [Vercel Hobby plan](https://vercel.com/docs/plans/hobby)
- [Netlify pricing](https://www.netlify.com/pricing/)

## Custom Domain Later

If you buy a domain such as `ajwithai.com`, you can connect it later in GitHub Pages. That keeps current hosting cost at zero until you are ready.

## Suggested Next Improvements

- Replace starter portfolio and testimonial text with real proof points over time
- Add a custom domain later when budget allows
- Add analytics when traffic grows
- Create additional pages for services, about, and case studies

## Files

- `index.html`: main page with services, founder, portfolio, testimonials, and contact form
- `styles.css`: site styling
- `script.js`: small interactive behavior

## Status

This version is ready to customize, commit, and deploy.
