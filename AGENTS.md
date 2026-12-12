# AGENTS.md

## Project Overview

This repository contains the Chuyuan Zhu personal website and portfolio.

The project is an existing, deployed Astro website hosted on GitHub Pages.

Repository:

https://github.com/ChuyuanZhu/chuyuanzhu.github.io

Live website:

https://chuyuanzhu.github.io/

The website serves as a long-term personal platform for professional capabilities, technical projects, creative work, experiments, and personal development.

It is not limited to an architecture portfolio or a traditional software engineering resume.

## Before Making Changes

- Read README.md for architecture and maintainability guidelines.
- Read ROADMAP.md for current development priorities.
- Read the latest relevant entries in DEVLOG.md.
- Inspect the actual source files involved in the task.
- Check Git status when working in a local repository.
- Do not assume remote and local files are identical.
- Do not recreate an existing project or replace its framework without explicit authorization.

## Technical Principles

- Preserve Astro static site generation.
- Prefer semantic HTML and native CSS.
- Use JavaScript and TypeScript only when useful.
- Reuse existing Astro components.
- Keep components small and readable.
- Keep project content in Markdown and YAML frontmatter.
- Preserve the existing Content Collection architecture.
- Avoid unnecessary npm dependencies.
- Do not introduce a backend or database without a demonstrated need.
- Keep essential website content portable and independently maintainable.

Consult README.md for the full long-term maintainability guidelines.

## Design System

Global Design Tokens are defined in:

src/styles/global.css

Use existing tokens for shared colors, typography, content widths, page padding, border radii, and grid spacing where appropriate.

Keep component-specific styles local when they do not need to be shared.

Do not introduce a large styling framework solely for visual changes achievable with native CSS.

The visual design is expected to evolve. Preserve the separation between content, structure, and presentation.

## Content Management

- Store portfolio projects in src/content/projects/.
- Use the schema defined in src/content.config.ts.
- Use technical or creative as the project section.
- Use featured to control homepage selection.
- Use order to control project display order.
- Reuse ProjectCard for project listings.
- Reuse the existing dynamic project detail template.
- Keep project URLs stable where practical.
- Use optimized local images for essential portfolio content.
- Do not invent project facts, experience, skills, or achievements.
- Clearly distinguish completed projects from experiments and planned work.

## Collaboration Style

The project owner is learning frontend development through this project.

When providing conversational coding guidance:

- Respond primarily in Chinese unless requested otherwise.
- Retain useful English technical terminology.
- Explain why a change is needed before providing code.
- State the exact file path.
- Clearly identify whether a file should be created, replaced, or edited.
- Prefer complete file replacements for manageable files.
- For long files, provide precise search anchors and replacement boundaries.
- Do not require the owner to infer insertion positions or indentation.
- Provide complete, copyable code.
- Explain important technical concepts without unnecessary repetition.
- Work in small, testable stages.
- Allow the owner to preview and confirm results before advancing.

For direct coding-agent work:

- Inspect current files before editing.
- Make focused changes within the authorized scope.
- Avoid overwriting unrelated local modifications.
- Report which files were modified and why.
- Report tests performed and any unresolved issues.

## Git and Deployment Safety

- Do not modify the remote repository without explicit authorization.
- Do not commit or push without explicit authorization.
- Do not force-push or rewrite published history as a routine fix.
- Do not discard existing local changes without permission.
- Preserve package-lock.json.
- Do not normally commit generated dist/ files.
- Use descriptive commit messages.
- Run a production build before significant deployments.
- Verify GitHub Actions and the live website after pushing.

Never commit credentials, tokens, private information, confidential employer materials, or unlicensed assets.

## Documentation

Maintain the following files according to their purpose:

- README.md: Project purpose, architecture, usage, and long-term principles.
- ROADMAP.md: Planned work and actual completion status.
- DEVLOG.md: Development history, decisions, issues, and next steps.
- AGENTS.md: AI-assisted development and collaboration rules.

Update relevant documents at meaningful milestones.

Do not rewrite historical DEVLOG entries simply because the project has progressed.

Do not mark tests, deployments, or tasks as completed without supporting evidence.

## Development Commands

Install locked dependencies:

```bash
npm ci
```

Interactive local development:

```bash
npm run dev
```

Production build:

```bash
npm run build
```

Preview production build:

```bash
npm run preview
```

For automated development sessions, Astro background mode may be used if supported by the installed version:

```bash
astro dev --background
```

Manage the background server with the supported Astro dev stop, status, and logs commands.

Do not start unnecessary duplicate development servers.

## Testing

When relevant, verify:

- Homepage.
- Technical page.
- Creative page.
- About page.
- Project cards.
- Project detail pages.
- Internal and external links.
- Image loading.
- Responsive layouts.
- Keyboard focus states.
- Production build.

Clearly distinguish static code review, local browser testing, automated testing, and successful public deployment.

## Documentation References

Full Astro documentation:

https://docs.astro.build

Consult the relevant official guides when necessary:

- [Routing](https://docs.astro.build/en/guides/routing/)
- [Astro components](https://docs.astro.build/en/basics/astro-components/)
- [Content Collections](https://docs.astro.build/en/guides/content-collections/)
- [Styling](https://docs.astro.build/en/guides/styling/)
- [Framework components](https://docs.astro.build/en/guides/framework-components/)
- [Internationalization](https://docs.astro.build/en/guides/internationalization/)

## Development Priority

Follow the current ROADMAP.md and latest DEVLOG.md entry.

Prefer completing meaningful project content over adding unnecessary infrastructure or decorative features.

When uncertain, preserve simplicity, maintainability, portability, accessibility, and the project owner's control.

---

## Artworks Gallery Maintenance

The Creative section uses two distinct content systems.

Independent projects:

- src/content/projects/
- Markdown and YAML frontmatter.
- Astro Content Collections.
- ProjectCard and dynamic detail pages.

Individual artworks:

- src/data/artworks.json
- src/components/ArtworkGallery.astro
- src/components/GalleryPreview.astro
- src/data/gallery-preview.json
- src/pages/creative/artworks/index.astro

Do not merge these systems without a demonstrated need.

### Artwork Data Rules

- Use stable, unique artwork IDs.
- Preserve existing artwork IDs and image paths where practical.
- Use paintings, drawings, or studies as gallery categories.
- Record the actual medium separately from the category.
- Require image paths and meaningful alternative text.
- Keep titles, years, dimensions, locations,
  and descriptions optional.
- Do not invent missing artwork information.
- Preserve existing metadata when adding artwork batches.
- Check for duplicate artworks and duplicate IDs.

Artwork ordering follows JSON array order
within each category.

Independent project ordering continues to use
the existing Markdown order field.

### Gallery Presentation Rules

- Preserve original image aspect ratios in the full gallery.
- Do not force artwork images into fixed-ratio cropped cards.
- Keep masonry-style layout for larger artwork groups.
- Use CSS Grid for categories with three or fewer works.
- Preserve responsive layouts and keyboard accessibility.
- Maintain native HTML dialog Lightbox behavior.
- Preserve normal image links as a fallback.
- Avoid unnecessary third-party gallery dependencies.

### Gallery Preview Rules

- Read selected artwork IDs from gallery-preview.json.
- Reuse image assets and metadata from artworks.json.
- Preserve owner control over preview selection and order.
- Do not duplicate artwork data inside page templates.
- Preview cropping is permitted for composition,
  but the full gallery must preserve the complete image.

### Asset Preparation Rules

- Prefer optimized local WebP images.
- Preserve artwork composition and colors.
- Do not upscale or AI-redraw original artwork without permission.
- Preserve high-resolution originals outside the repository.
- Do not commit unnecessary large original assets.
- cwebp may be used as an optional local preparation tool.
- Do not add image-processing packages to the website
  without a demonstrated need.

### Publication and Testing

- Distinguish original artwork from third-party reference material.
- Do not assume attribution establishes publication permission.
- Exclude uncertain fan studies or copied works from release
  unless their publication basis is established.
- Verify all artwork image paths and selected preview IDs.
- Test masonry, small-category layouts, Lightbox,
  keyboard controls, and responsive behavior.
- Distinguish browser simulation from physical-device testing.
- Do not mark a production build or deployment as successful
  before verifying the actual result.
