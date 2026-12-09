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
