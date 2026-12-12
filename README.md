# Chuyuan Zhu — Personal Website & Portfolio

A personal website and evolving portfolio documenting my technical projects, creative work, professional capabilities, interests, and things I design and build.

**Live site:** https://chuyuanzhu.github.io/  
**Repository:** https://github.com/ChuyuanZhu/chuyuanzhu.github.io

> **Project status:** Homepage V1, Creative Portfolio, and Artworks Gallery V2 are complete locally and have passed local browser testing and production build. Deployment verification is pending. The next major priority is Technical Portfolio development.

## Purpose

This website is intended to be a long-term, independently maintainable personal website and portfolio.

It serves as a platform for:

- Professional development and career opportunities.
- Demonstrating technical skills through real projects.
- Sharing personal tools, experiments, and open-source projects.
- Documenting engineering, electronics, embedded systems, and physical making.
- Showcasing architecture, art, and creative design.
- Recording personal learning and development over time.

It is not limited to an architecture portfolio or a software engineering resume. The website should evolve alongside my interests, capabilities, and career.

## Website Structure

- **Home:** Personal introduction, automatically selected projects, section navigation, and About preview.
- **Technical:** Software, web applications, data science, automation, IT, engineering, electronics, embedded systems, and technical experiments.
- **Creative:** Architecture, illustration, painting, design, woodworking, leathercraft, 3D art, and hands-on making.
- **About:** Personal background, professional experience, skills, interests, and contact information.

Project categories remain flexible. Projects should be classified according to the capabilities and outcomes they primarily demonstrate.

## Technology

- Astro for static site generation, routing, and reusable components.
- HTML and CSS for structure and visual design.
- JavaScript and TypeScript only where useful.
- Markdown and YAML frontmatter for project content.
- Astro Content Collections for structured project data.
- Native CSS Custom Properties for Design Tokens.
- Git and GitHub for version control.
- GitHub Actions and GitHub Pages for automated deployment.

The published website consists of static HTML, CSS, images, and necessary JavaScript. Browsers do not need Astro to view it.

## Architecture

The project follows three primary layers.

### Presentation Layer

Controls visual appearance:

- Global Design Tokens.
- Typography and colors.
- Spacing and responsive layouts.
- Component-specific CSS.

### Structure Layer

Controls page structure and presentation logic:

- Shared site layout.
- Reusable project cards.
- Portfolio section templates.
- Homepage sections.
- Automatically generated project detail pages.

### Content Layer

Stores portfolio content independently:

- Markdown project files.
- YAML frontmatter.
- Content Collection schema.
- Images and supporting assets.

Visual redesigns should not require rewriting existing project content.

## Project Structure

```text
.github/workflows/deploy.yml
public/
src/
  assets/
  components/
    PortfolioHeader.astro
    PortfolioPage.astro
    ProjectCard.astro
    Welcome.astro
  content/
    projects/
  layouts/
    Layout.astro
  pages/
    index.astro
    technical/index.astro
    creative/index.astro
    about/index.astro
    [section]/[id].astro
  styles/
    global.css
  content.config.ts
astro.config.mjs
package.json
package-lock.json
README.md
ROADMAP.md
DEVLOG.md
AGENTS.md
```

Some unused starter components remain and may be reviewed later.

## Local Development

Use a Node.js version supported by the version of Astro declared in this repository.

```bash
npm ci
npm run dev
npm run build
npm run preview
```

Development website:

http://localhost:4321/

The `dist/` directory is generated build output, not the primary website source. Do not edit it manually or normally commit it to Git.

## Global Design System

Global Design Tokens are maintained in:

`src/styles/global.css`

They include:

- Background and text colors.
- Accent colors.
- Surface and border colors.
- Body and heading fonts.
- Content widths.
- Desktop and mobile page padding.
- Card and button border radii.
- Project grid spacing.

The global stylesheet is imported by `src/layouts/Layout.astro`.

Pages and components should reference existing tokens when appropriate.

Example:

```css
color: var(--color-text);
background: var(--color-surface);
max-width: var(--width-content);
```

Keep component-specific layout values local when they do not need to be shared.

The current visual identity is a minimal, neutral starting point and can be redesigned incrementally.

## Adding or Editing a Portfolio Project

Create or edit a Markdown file in:

`src/content/projects/`

Example: `my-project.md`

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
featured: true
order: 10
---

## Overview

Describe what you made and why.

## Process

Explain the design or development process.

## Outcome

Show the result and what you learned.
```

The current section values are `technical` and `creative`.

New projects automatically appear in their corresponding portfolio section.

Projects with `featured: true` automatically appear in the homepage Selected Projects section.

Projects are sorted by their `order` value. Lower values appear first.

Optional fields include:

- cover
- tags
- featured
- order
- github
- demo

See `src/content.config.ts` for the authoritative schema.

For a project stored as `my-project.md` in the Technical section, the generated URL is:

`/technical/my-project/`

The detail-page template already renders the project title as an H1 heading. Start Markdown body sections with H2 headings.

Keep published URLs stable whenever possible.

## Image and Asset Management

Store essential website images locally in the repository when size and licensing allow.

Recommended structure:

```text
public/images/
  creative/
    project-name/
      cover.webp
      image-01.webp
      image-02.webp
  technical/
    project-name/
      cover.webp
      screenshot-01.webp
```

Use descriptive filenames and web-optimized images.

Keep original high-resolution images, design files, and other large source assets in a separate backup.

Avoid depending on temporary third-party image URLs.

## Long-term Maintainability Guidelines

Prefer small, reversible improvements over adding unnecessary complexity.

Significant exceptions should be documented in DEVLOG.md or the relevant commit.

### 1. Use Web Standards First

- Prefer semantic HTML and native CSS.
- Use vanilla JavaScript only when genuinely useful.
- Do not introduce React, Vue, large UI frameworks, or animation libraries solely for effects achievable with CSS.
- Favor graceful behavior when JavaScript is unavailable.

### 2. Keep Astro Components Small and Reusable

- Preserve shared layouts and existing reusable components.
- Keep page files focused on data and page-specific content.
- Avoid duplicating large amounts of layout code and CSS.
- Avoid premature abstraction.
- Prefer readable naming and simple component interfaces.

### 3. Separate Content from Presentation

- Keep project content and metadata in Markdown.
- Validate metadata through the Content Collection schema.
- Avoid hard-coding portfolio items into page templates.
- Preserve original content and editable source materials.
- Reuse existing Design Tokens where appropriate.

### 4. Own Important Assets

- Store essential website assets locally when practical.
- Optimize images before committing them.
- Keep high-resolution originals separately backed up.
- Provide meaningful image alternative text.
- Retain independent copies of externally hosted project assets.

### 5. Minimize Dependencies

- Prefer Astro and browser-native capabilities.
- Add dependencies only for a clear need.
- Evaluate maintenance, licensing, size, and migration costs.
- Keep package-lock.json committed.
- Use npm ci for reproducible installations.
- Upgrade dependencies deliberately and test each significant change.

### 6. Design for Accessibility and Responsiveness

- Use semantic headings and landmarks.
- Maintain visible keyboard focus states.
- Test desktop and mobile layouts.
- Ensure sufficient color contrast and readable text.
- Prevent images and content from overflowing.
- Respect reduced-motion preferences for nonessential animation.
- Keep image-heavy project pages efficient.

### 7. Protect Portability and Privacy

- Keep the website static-first.
- Avoid mandatory backend services or databases.
- Never commit credentials, tokens, private client data, or confidential work.
- Confirm permission to publish project materials.
- Use public, anonymized, or independently created examples when demonstrating professional capabilities.
- Avoid essential features that disappear when a vendor or subscription ends.

### 8. Make Small, Testable Changes

- Develop incrementally.
- Test changes locally.
- Run npm run build before significant deployments.
- Verify navigation and project detail pages.
- Use descriptive commit messages.
- Avoid force-pushing or rewriting published history as a routine fix.
- Verify GitHub Actions after pushing.

### 9. Keep Documentation Current

- README.md: Project purpose, architecture, usage, and long-term guidelines.
- ROADMAP.md: Development plans and completion status.
- DEVLOG.md: Development history, decisions, issues, and next steps.
- AGENTS.md: AI-assisted development and collaboration guidelines.

Update documents when relevant, not automatically after every small change.

### 10. Keep an Exit and Recovery Path

- Preserve Git history and dependency lockfiles.
- Back up important source materials and original assets independently.
- Optionally archive successful static builds at major milestones.
- Keep Markdown content and assets portable.
- Prefer reversible, incremental migrations.

## Development Workflow

1. Review Git status and relevant project documentation.
2. Define a small and testable development goal.
3. Inspect the current source code.
4. Make changes locally.
5. Preview and test.
6. Run a production build.
7. Update relevant documentation.
8. Commit and push.
9. Verify the deployment and live website.

## Pre-push Checklist

- [ ] New or edited content is accurate and publishable.
- [ ] No credentials or confidential information are included.
- [ ] Navigation, links, and images work.
- [ ] Relevant responsive layouts have been tested.
- [ ] npm run build completes successfully.
- [ ] Relevant project documentation is updated.
- [ ] The commit message describes the change.
- [ ] GitHub Actions succeeds after pushing.
- [ ] The live website is verified after deployment.

## Deployment

A push to main triggers the GitHub Actions deployment workflow.

```bash
git status
git add .
git commit -m "Describe the change"
git push
```

Keep local network and proxy configuration outside the repository.

If the remote repository has changed, inspect and synchronize carefully before pushing.

## Next Development Priorities

See ROADMAP.md for the current development plan.

Immediate priorities:

- Complete Creative Portfolio deployment verification.
- Develop and document real Technical projects.
- Complete Wine Picker project content.
- Explore software tools, automation, data projects,
  electronics, embedded systems, and physical making.

Further creative works and visual improvements
will be added incrementally.

---

Built and maintained as an evolving personal project.

---

## Artworks Gallery

The Artworks Gallery provides a lightweight way to display
individual artworks without creating a separate project page
for every piece.

Gallery URL:

`/creative/artworks/`

### Content Organization

The Creative section supports two complementary content systems:

1. Individual Projects
   - Markdown and Astro Content Collections.
   - Dedicated project detail pages.
   - Suitable for concept-driven work and complete projects.

2. Artworks Gallery
   - JSON-based artwork metadata.
   - Shared gallery presentation.
   - Suitable for paintings, drawings, and smaller experiments.

Gallery categories:

- `paintings`: Watercolor, acrylic, acrylic marker, and related media.
- `drawings`: Pen, pencil, colored pencil, and line work.
- `studies`: Studies, experiments, and smaller creative exercises.

Categories describe the primary presentation of an artwork.
Individual media are recorded separately.

### Gallery Architecture

```text
src/
  components/
    ArtworkGallery.astro
    GalleryPreview.astro
  data/
    artworks.json
    gallery-preview.json
  pages/
    creative/
      index.astro
      artworks/
        index.astro

public/
  images/
    creative/
      artworks/
        paintings/
        drawings/
        studies/
```

### Adding an Artwork

1. Prepare a web-optimized image.
2. Preserve the original artwork aspect ratio.
3. Store the image in the appropriate artworks directory.
4. Add an entry to `src/data/artworks.json`.
5. Preview the gallery locally.

Example:

```json
{
  "id": "my-artwork",
  "category": "paintings",
  "medium": "Watercolor on paper",
  "image": "/images/creative/artworks/paintings/my-artwork.webp",
  "alt": "A watercolor landscape with trees and mountains"
}
```

Required fields:

- id
- category
- image
- alt

Optional fields:

- title
- medium
- year
- dimensions
- description
- location

Do not invent unknown artwork information.
Optional fields may be omitted.

Artwork display order within each category follows
the order of entries in artworks.json.

### Gallery Presentation

The gallery uses native CSS multi-column layout
to create a masonry-style presentation.

Categories containing three or fewer artworks
use a horizontal CSS Grid layout instead.

The gallery preserves original image aspect ratios
and supports responsive desktop and mobile layouts.

An HTML dialog and native JavaScript provide
an in-page Lightbox with:

- Full-image viewing.
- Previous and next navigation within the current category.
- Keyboard navigation.
- Escape-to-close support.
- Artwork metadata.
- Focus restoration after closing.

Standard image links remain available as a fallback
when JavaScript is unavailable.

No additional npm dependencies are required.

### Selecting Gallery Preview Artworks

The Creative page displays selected gallery artworks
using the configuration file:

`src/data/gallery-preview.json`

Example:

```json
[
  "tree-lined-road",
  "harbor-reflections",
  "blue-iguana",
  "half-dome-yosemite"
]
```

Use existing artwork IDs to select representative works.

The order of IDs determines the preview composition.

The preview currently displays up to four artworks.
Artwork images and metadata are read directly from artworks.json.

The preview may crop images for its editorial composition.
The full gallery and Lightbox preserve the complete image.

### Image Optimization

Prefer WebP for website images.

Keep high-resolution originals outside the public repository.

Preserve artwork composition, proportions, and colors.
Avoid unnecessary upscaling and excessive compression.

The local cwebp command-line tool may be used:

```bash
cwebp -q 88 -m 6 -resize 2800 0 input.webp -o output.webp
```

Adjust image quality and resolution according to the artwork.

cwebp is an optional local asset preparation tool,
not a website runtime dependency.

### Content Ownership

Distinguish original artwork from third-party references.

Document known sources and ownership where relevant.
Attribution does not replace permission to publish.

Do not publish confidential materials or third-party assets
without an appropriate legal basis.

Keep fan studies, copies, and uncertain reference materials
outside the public portfolio when publication rights
have not been established.
