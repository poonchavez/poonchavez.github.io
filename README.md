# Chavez Poon's Personal Portfolio Website

A static personal portfolio website for Chavez Poon, published at [poonchavez.github.io](https://poonchavez.github.io/).

## Stack

- **HTML5** provides the page structure and content containers.
- **CSS3** handles layout, responsive styling, animations, and reduced-motion support. The site uses the Lato font from Google Fonts.
- **Vanilla JavaScript** powers the animated particle canvas, responsive navigation, section tracking, project cards, dark mode, and a small Markdown renderer.
- **Markdown** files in `assets/markdown/` contain the Who am I, Skills, Websites, and Contact section content. `index.html` loads and renders them in the browser.
- There is no application framework, package manager, build step, or runtime dependency.

## Appearance

Use the moon or sun button at the end of the navigation bar, after **Contact**, to switch between light and dark themes. The selection is saved in the browser and restored on the next visit. Light mode is used when no preference has been saved.

## Repository layout

```text
.
├── index.html                 # Page markup and client-side behavior
├── assets/
│   ├── css/site.css           # Site styles
│   ├── favicon.svg            # Default favicon
│   └── markdown/              # Content for the portfolio sections
├── profile-3d-contrib/        # Generated GitHub contribution graphics
└── .github/workflows/
    └── profile-3d.yml         # Scheduled contribution graphic generation
```

## Run locally

Serve the repository root over HTTP so the browser can fetch the Markdown files. For example, with Python 3:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000>. No install or compilation step is needed.

## Deploy

This repository is named `poonchavez.github.io`. The workflow at `.github/workflows/deploy-pages.yml` publishes the site to GitHub Pages whenever changes are pushed to `main`, or when started manually.

To enable the workflow, open **Settings → Pages** in the repository and set **Build and deployment → Source** to **GitHub Actions**. Then push a change to `main` or run **Deploy website to GitHub Pages** from the **Actions** tab.

The workflow stages `index.html`, `assets/`, and `profile-3d-contrib/` as a static artifact; no build command or package installation is needed. Once the deployment completes, the site is available at <https://poonchavez.github.io/>.

## GitHub Actions

The workflow at `.github/workflows/profile-3d.yml` generates the profile contribution graphics daily and can also be started manually from the **Actions** tab. It commits generated files back to the repository using the workflow's `GITHUB_TOKEN`, so the repository's Actions settings must allow the workflow to write contents.
