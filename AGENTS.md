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
- Make safe assumptions; ask only when necessary.
- Follow existing formatting and naming patterns.
- Sort lists alphabetically by default unless there is a clear reason not to.
- Do not add licenses/headers unless explicitly requested.
- Preserve content authorship style in `src/content/**`.

### Git commits

- Do not create Git commits on `main`; always work on a feature branch.
- Do not Git push to `main`; always push to a feature branch.
- Use descriptive branch names such as `test-astro-integrations`.
- Format Git commit messages in the following style:

  ```text
  Imperative commit title limited to 50 characters

  Begin by describing how the code works now and why a change is needed.
  The commit message body can be detailed. Full paragraphs are acceptable.
  Lines in commit message paragraphs should be limited to 72 characters.

  Summarize changes by saying "This commit will" and using the imperative.

  - The end of the commit message should have a list of references.
  - Add an unordered list item for each URL.
  - Do not hard wrap URLs. URLs can exceed 72 characters if needed.
  ```

### GitHub pull requests

- Always open GitHub pull requests in draft mode.
- Each time a new commit is pushed to a pull request branch, check the pull request title and description and update them if needed to match the current state of the pull request.
- Format GitHub pull request titles and descriptions in the following style:
  - Limit the PR title to around 50 characters so it fits into a squash commit title.
  - Include a concise PR description with these sections:
    - `## Description`: background and context on why the PR is needed. Do not summarize code changes in this section; that will be done in the next section.
    - `## Changes`: summarize changes using the imperative mood. Explain what will change and why. Unordered lists can be helpful here; preface the list in the imperative mood (e.g. "This PR will:"), then state each list item in the imperative mood (e.g. "Fix incorrect styling"). Place terminal output/log snippets in fenced code blocks inside HTML `<details><summary>...</summary> ... </details>` sections.
    - `## Related`: unordered list of links to related resources. Do not link the PR to itself.
  - In the PR description, GitHub autolinked references should be used to refer to issues, PRs, commits, GitHub security advisories, and other supported links. GitHub permanent links to code snippets (permalinks) should be used when referencing code in the same repository as the PR. Permalinks should be on separate lines so they render properly. Non-GitHub URLs should be formatted as Markdown links with descriptive titles (no bare URLs).
  - Format the PR body with Prettier using the equivalent command-line overrides so the text wraps at 72 characters for use in squash commit messages:
    ```sh
    echo "<pr-body>" | pnpm exec prettier --parser markdown --print-width 72 --prose-wrap always
    ```

### MCP servers

- Always use the Astro MCP server to answer questions about Astro and search the Astro documentation (docs.astro.build).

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

## Agent workflow for this repo

1. Read relevant files first (`README.md`, `package.json`, CI workflow, and touched modules).
2. Implement minimal, targeted changes.
3. Run validation commands.
4. Commit on a non-`main` branch.
5. Open a PR (or report exact error if repo settings prevent it).
6. Wait for required status checks to complete.
7. Ensure the PR passes all required status checks; if checks fail, read logs and add commits to fix the failing checks.
