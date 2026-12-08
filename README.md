# Chuyuan Zhu — Personal Website

A personal website and growing portfolio for **technical projects, architecture, art, design, and things I make**.

**Live site:** https://chuyuanzhu.github.io/  
**Repository:** https://github.com/ChuyuanZhu/chuyuanzhu.github.io

> **Project status:** Live, with the core portfolio system working. The homepage, visual identity, and some project content are still being developed. Some current projects are demos/placeholders.

## Purpose

This website is intended to be a **long-term, independently maintainable portfolio**, not a one-off page or a subscription-based website. Its content should remain easy to update, export, and host elsewhere.

- **Technical:** Web applications, data projects, automation, and experiments.
- **Creative:** Architecture, illustration, art, and physical making.
- **About:** Background and contact information.
- **Home:** An introduction and, in a future update, a selection of featured work.

## Technology

- **Astro** for static site generation, routing, and reusable components.
- **HTML and CSS** for structure and design; **JavaScript/TypeScript** only when useful.
- **Markdown + YAML frontmatter** for project content.
- **Git + GitHub** for version history and source hosting.
- **GitHub Actions + GitHub Pages** for automated static deployment.

The published site is static HTML, CSS, images, and any necessary JavaScript. Browsers do **not** need Astro to view it.

## Project structure

```text
.github/workflows/deploy.yml    # Automatic GitHub Pages deployment
public/                         # Public static files (add project images here)
src/
  components/                   # Reusable UI, including ProjectCard and PortfolioPage
  content/projects/             # One Markdown file per portfolio project
  content.config.ts             # Project metadata schema
  layouts/Layout.astro          # Shared header, navigation, footer, styles
  pages/
    index.astro                 # Home
    technical/index.astro       # Technical project listing
    creative/index.astro        # Creative project listing
    about/index.astro           # About
    [section]/[id].astro        # Automatically generated project detail pages
astro.config.mjs                # Site URL and Astro configuration
package.json                   # Commands and dependencies
package-lock.json              # Dependency lockfile
ROADMAP.md                     # What to build next
DEVLOG.md                      # Work completed, problems, and next-session notes
```

## Local development

Use a Node.js version supported by the version of Astro in this repository. Check `package.json` for the project's declared requirement.

```bash
npm ci                 # Install exact locked dependencies
npm run dev            # Local development: http://localhost:4321/
npm run build          # Build static site into dist/
npm run preview        # Preview the production build locally
```

`dist/` is generated output, **not** the primary source of the website. Do not edit it by hand or normally commit it to Git.

## Adding or editing a portfolio project

Create or edit a Markdown file in `src/content/projects/`, for example `my-project.md`:

```md
---
title: "My Project"
description: "A short, informative description."
section: "technical"
category: "web-app"
year: 2026
cover: "/images/technical/my-project/cover.webp"
tags:
  - HTML
  - CSS
featured: false
order: 10
---

## Overview

Describe what you made and why.

## Process

Explain the design or development process.

## Outcome

Show the result and what you learned.
```

The current `section` values are `technical` and `creative`; new projects appear automatically in the corresponding section. The project filename becomes the URL slug (for example, `/technical/my-project/`). Optional fields include `cover`, `tags`, `featured`, `order`, `github`, and `demo`; see `src/content.config.ts` for the source of truth.

The detail-page template already renders the project's main `<h1>` from `title`. Start the Markdown body with `##` headings to avoid duplicate top-level headings. Keep filenames and published URLs stable when possible; if a public URL must change, consider redirects or updating incoming links.

## Long-term Maintainability Guidelines / 长期维护规范

These are the default rules for future work on this site. **Prefer small, reversible improvements over adding complexity.** Any significant exception should be documented in the commit message or `DEVLOG.md`.

### 1. Use web standards first

- Prefer **semantic HTML and native CSS** for layout, typography, responsiveness, and simple animations.
- Add **vanilla JavaScript** only for interactions that genuinely need it.
- Do not add React, Vue, a UI component system, or a heavy animation library solely for a visual effect achievable with CSS.
- Favor graceful behavior when JavaScript is unavailable for content pages.

### 2. Keep Astro components small and reusable

- Preserve the shared `Layout.astro`, `PortfolioPage.astro`, and `ProjectCard.astro` approach.
- Put shared layouts and patterns in components; keep page files focused on data and page-specific content.
- Avoid copying the same layout and CSS into multiple pages. Avoid abstracting a component before there is a real reuse case.
- Prefer readable naming, simple props, and clear code over clever shortcuts.

### 3. Separate content from presentation

- Keep project descriptions and metadata in **Markdown**, with YAML frontmatter validated by `src/content.config.ts`.
- Use a consistent metadata schema for Technical and Creative projects; extend it deliberately when new needs arise.
- Do not hard-code portfolio items into the homepage or section pages when the collection can supply them.
- Preserve original text and editable source files where possible, including the original architecture portfolio materials.

### 4. Own important assets

- Keep the website's essential project images and supporting files in the repository when size and licensing allow.
- Use descriptive, consistent filenames and paths, e.g. `public/images/architecture/project-name/cover.webp`.
- Optimize web images before committing them; keep high-resolution originals in a **separate backup**, not necessarily in Git.
- Provide meaningful alt text. Avoid relying on temporary third-party image URLs for essential content.
- If large videos or interactive demos must be hosted elsewhere, retain a local master or independent copy where practical.

### 5. Minimize dependencies and make builds reproducible

- Prefer Astro's built-in capabilities before installing third-party packages.
- Add a dependency only for a clear need; check its maintenance, license, size, and migration cost.
- Keep `package-lock.json` committed and use `npm ci` for reproducible installs.
- Upgrade Astro, Node.js, and GitHub Actions deliberately, **one change at a time**, after checking compatibility and running a build.
- Do not upgrade dependencies merely to have the newest version; address security and compatibility fixes appropriately.

### 6. Design for accessibility and multiple screens

- Use semantic headings (one primary H1 per page), landmarks, labels, and descriptive links.
- Make navigation and interactive elements usable with a keyboard, with visible focus states.
- Test mobile and desktop layouts, color contrast, readable type sizes, and images that do not overflow.
- Respect reduced-motion preferences for nonessential animation.
- Keep page load light, especially on image-heavy architecture projects.

### 7. Protect portability and privacy

- Keep essential portfolio pages **static-first**, avoiding mandatory server-side databases or third-party APIs for their content.
- Keep the GitHub repository public-safe: **never commit passwords, tokens, `.env` secrets, private client data, or confidential work**.
- Ensure you have permission to publish each project, its images, and any code or third-party assets.
- Avoid creating features whose content disappears when a vendor or subscription ends.

### 8. Make small, testable changes

- Work in small steps; verify the site locally before committing.
- Run `npm run build` before significant deployments and confirm it completes without errors.
- Test Home, Technical, Creative, About, a project card, and a project detail page when relevant.
- Use descriptive Git commit messages. Do not force-push or rewrite published history as a routine fix.
- Check GitHub Actions after pushing, and confirm the live site works after a deployment.

### 9. Keep the documentation current

- **README.md:** Project purpose, setup instructions, and maintainability rules (this file).
- **ROADMAP.md:** Planned work and actual completion status.
- **DEVLOG.md:** What changed in each work session, problems and solutions, and the next concrete step.
- Update ROADMAP and DEVLOG at meaningful milestones; do not create unnecessary project-management files.

### 10. Keep an exit and recovery path

- Keep the repository, lockfile, Markdown content, and original media backed up independently where practical.
- At major milestones, archive a successful `dist/` build as an **optional static-site fallback**; do not treat it as a substitute for source code.
- If GitHub Pages becomes unsuitable, the static build can be hosted elsewhere. If Astro becomes unsuitable, the Markdown, assets, HTML/CSS design choices, and Git history remain reusable, though components may need rewriting.
- Prefer reversible, incremental migrations over wholesale rewrites.

## Pre-push checklist

- [ ] The new or edited content is accurate and publishable.
- [ ] No secrets, private information, or unlicensed assets were added.
- [ ] Page links, images, and keyboard navigation work as expected.
- [ ] `npm run build` completes successfully.
- [ ] `ROADMAP.md` / `DEVLOG.md` are updated if this is a milestone.
- [ ] The Git commit message explains the change.
- [ ] After push, the GitHub Actions deployment succeeds.

## Deployment

A push to `main` triggers `.github/workflows/deploy.yml`, which builds Astro and deploys the generated site to GitHub Pages. Changes to source files are not published until committed and pushed.

```bash
git status
git add .
git commit -m "Describe the change"
git push
```

If the remote was updated elsewhere, first inspect your local changes and synchronize carefully; do not blindly overwrite remote history. Proxy configuration, if needed on a particular computer or network, should stay **outside** the public repository.

## Next development priorities

See `ROADMAP.md` for current details. The immediate priorities are a designed homepage, automatic featured-project display, a consistent visual identity, and replacing placeholder projects with real architecture and technical work.

---

Built and maintained as an evolving personal project. Content and code remain versioned in this repository.
