# Agent Instructions: tiponero-docs

Docusaurus 3 site for Tiponero at docs.tiponero.org. Content lives in `docs/`. The site builds from `docusaurus.config.ts` and `sidebars.ts`.

## Commands

| Task | Command |
|---|---|
| Install | `npm install` |
| Dev server on port 3000 | `npm start` |
| Production build | `npm run build` |
| Serve the build | `npm run serve` |
| Type check | `npm run typecheck` |

- Run `npm run build` before each commit. `docusaurus.config.ts` sets `onBrokenLinks: 'throw'`, so a broken internal link fails the build.
- `build/` and `.docusaurus/` are generated and ignored.
- After a `package.json` change, run `npm install` and commit `package-lock.json` with it.

## Layout

| Path | Contents |
|---|---|
| `docs/` | One folder per section, one file per page |
| `docs/<section>/_category_.json` | Section label, `position`, and link type |
| `docs/architecture/` | Overview, tech stack, project structure, system architecture, data model, flows |
| `docs/development/` | Maintainer notes: templ toolchain, Nix packaging |
| `src/css/custom.css` | Brand colors and fonts |
| `src/pages/index.tsx` | Redirect to `/docs/intro` |
| `static/img/` | Logo and favicon |
| `../tiponero-core/`, `../tiponero-landing/`, `../tiponero-api-collection/` | Sibling projects |

## Sections and Sidebar

`sidebars.ts` autogenerates the sidebar from folders. The `position` value in `_category_.json` sets the order:

| Position | Section |
|---|---|
| 1 | Introduction (page) |
| 2 | Getting Started |
| 3 | Configuration |
| 4 | Architecture |
| 5 | API Reference |
| 6 | Widgets |
| 7 | Admin Panel |
| 8 | Deployment |
| 9 | Development |

A category either shows a generated index (`"type": "generated-index"`) or opens a page. The page form is `"type": "doc", "id": "architecture/overview"`. Architecture uses a landing page.

## Page Rules

- Frontmatter holds `title` and `sidebar_position`. The H1 repeats the title.
- Link to other pages with site paths such as `/docs/architecture/data-model` or `/docs/architecture/overview`. Relative `.md` links fail the build.
- Put diagrams in ```` ```mermaid ```` fences. The Mermaid theme renders them in the browser, not in the static HTML.
- Use a language tag on code fences. Use inline code for identifiers and paths.
- The MDX loader parses `{...}` and `<...>` outside code as JSX. Wrap such text in backticks.
- Follow the STE style of the existing pages: short sentences, active voice, one name for one thing.

## Keep the Pages True

- The Go source in `../tiponero-core` is the source of truth. Check behavior before you document it.
- `../tiponero-core/docs/` holds the originals of the architecture pages (system architecture, data model, flows). When behavior changes, update the core document and the page here.
- The Architecture section does not describe the same thing twice. `overview.md` holds the glossary and reading paths. The other pages hold the detail.
- Page URLs are published. Keep file names stable. If a page must disappear, tell the owner, because inbound links will break.
