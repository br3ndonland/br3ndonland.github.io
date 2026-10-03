# AGENTS.md

Instructions for coding agents working in this repository.

## Project overview

- Personal website built with Astro.
- Package manager: `pnpm`.
- Primary source directories:
  - `src/components/` (UI components)
  - `src/layouts/` (layout templates)
  - `src/pages/` (routes)
  - `src/content/` (project/work content)
  - `src/styles/` (global styles)
  - `public/` (static assets)

## Working agreements

### Output

- Use ASCII characters only in all written output, code comments, commit messages, and documentation. Forbidden characters include em/en dashes (— –), curly quotes (“ ” ‘ ’), ellipses (…), or other non-ASCII Unicode. Prefer plain ASCII equivalents at all times. The only exceptions to this rule are box-drawing characters (├, └, │, ─) in tree diagrams.
- Default to pragmatic, concise communication.
- Keep edits minimal and well-scoped; explain changes.
- Prefer local context; use the web only when needed.
- Follow existing formatting and naming patterns.
- Sort lists alphabetically by default unless there is a clear reason not to.
- Do not add licenses/headers unless explicitly requested.
- Preserve content authorship style in `src/content/**`.

## Required local validation

Run these commands from repository root before opening a PR:

```bash
pnpm install --frozen-lockfile
pnpm run check
pnpm run check:middleware
pnpm run build
pnpm run test
```

Notes:

- `pnpm run check` runs Prettier, cspell, and `astro check`.
- `pnpm run check:middleware` type-checks the Vercel middleware (`middleware.ts`) with `tsc`.
- Build should succeed without changing deployment configuration.
- Do not run local server or watch commands (for example, `astro dev`, `pnpm run dev`, `pnpm run start`, `pnpm run test:watch`, `python -m http.server`, or `vitest` without arguments). Instead, run `pnpm run build` to verify successful builds after making changes. Optionally, to serve the site after building, run `pnpm run preview`. Agents may run `pnpm run preview` without prompting when needed for local browser verification. Bind the server to `127.0.0.1` and stop it before finishing the task.

## CI expectations

GitHub Actions workflow: `.github/workflows/ci.yml`

- Triggers on pull requests and pushes to `main`.
- CI job performs:
  - checkout (with Git LFS)
  - pnpm + Node setup from repo variables
  - `pnpm install --frozen-lockfile`
  - `pnpm run check`
  - `pnpm run check:middleware`
  - `pnpm run build --site "https://${GITHUB_REPOSITORY##*/}"`

Keep contributions compatible with this sequence.

## Content and assets

- Media assets and other large files in this repository are stored with Git LFS.
- Git LFS is installed separately from Git. If the `git-lfs` command is not available, prompt the user to install it first.
- After cloning the repository, download LFS objects:
  ```sh
  git lfs install
  git lfs pull
  ```
- Prefer editing existing content files rather than moving directories.
- Keep frontmatter valid for markdown/MDX content in `src/content/**`.
- If cspell flags accepted technical terms (for example, framework-specific words), add them to `cspell.json`; do not add misspellings.
- When adding images/assets:
  - place route-served static files in `public/`
  - use `src/images/` for source images processed in Astro where appropriate

### Markdown discovery

The Markdown integration generates `llms.txt` from the same rendered public pages as the `.md` endpoints. Do not maintain a separate page or collection list. When adding routes or sections, provide meaningful page titles and descriptions and preserve automatic discovery, Markdown negotiation, and the generation coverage in `tests/unit/markdown.test.ts`.

### Awesome Discs collection

Awesome Disc metadata lives in `src/content/awesome-discs/awesome-discs.json` and is validated by the `awesomeDiscs` schema in `src/content.config.ts`. The project page derives its yearly lists from this data. Do not add a parallel hand-written list to `src/content/projects/awesome-discs.mdx`.

To add releases, invoke the repository skill with `$awesome-discs URL1 URL2`, or select `awesome-discs` using `/skills`.

### Blog collection

The RSS feed at `/rss.xml` includes full rendered content from published blog, project, and work entries. Keep feed discovery and navigation links synchronized with the feed route.

Blog posts live in one flat `src/content/blog` directory and are validated by the `blog` schema in `src/content.config.ts`. Do not use date subdirectories. Preserve original publication dates for backdated posts.

When editing a post, review its author-supplied `dateUpdated` and set it to the date of the latest substantive editorial revision. Do not advance it for formatting-only changes, routine metadata maintenance, or importing unchanged content. Preserve known historical revision dates when importing older posts. Keep this guidance synchronized with the implementation as it changes, including during an ongoing conversation.

## Dependency and tooling changes

- Do not downgrade dependencies unless explicitly asked.
- If dependency changes are made, run `pnpm dedupe` and full validation (`check`, `build`, `test`).
- Keep dependency updates scoped and justified.
- To update Astro and related dependencies, run `pnpm -s dlx @astrojs/upgrade && pnpm dedupe`.
  - `@astrojs/upgrade` passes exact versions to `pnpm add`, so pnpm replaces existing semver ranges in `package.json` with exact versions. After upgrading, restore each upgraded package's previous range prefix (for example, `^`) on the new version, then run `pnpm install` so the lockfile specifiers match.
- The custom Markdown plugins in `src/plugins/satteri/` import `satteri` directly, and `@astrojs/markdown-satteri` depends on its own `satteri` version. Keep the direct `satteri` range in `package.json` matched to the range that `@astrojs/markdown-satteri` declares. Because `satteri` is on `0.x`, a caret range does not cross minor versions, so `pnpm up` will not move it to a new minor. After updating either package, run `pnpm why satteri` and confirm a single version is installed. Two versions cause type errors where plugins are passed to the processor.
