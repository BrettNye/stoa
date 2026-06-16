# Stoa documentation site (Astro Starlight) — design

**Date:** 2026-06-16
**Status:** approved (brainstorming) → ready for implementation plan
**Motivation:** The README has become a kitchen sink — it carries embedded release notes for v0.3/v0.4/v0.5 plus install, a 43-tool quick reference, server mode, the dashboard, and the CLI. The `vault_*` surface is large and cross-referential, breaking changes now occur between minors, and the project is a published product (npm `@stoa-mcp/cli` + Docker image) with external contributors arriving. A navigable, searchable doc site is warranted; the README should shrink to a landing page.

## Decisions (locked during brainstorming)

1. **Generator:** Astro Starlight (fits the existing TS/Node + Vite toolchain; ships Pagefind search and a sidebar out of the box).
2. **Versioning:** Latest-only. No multi-version plugin. History lives in `CHANGELOG.md` + GitHub Releases.
3. **Content home:** Relocate the user-facing docs into the Starlight content collection; they become the single source of truth. No build-time copy/symlink of `docs/`.
4. **URL:** Default GitHub Pages project page — `https://brettnye.github.io/stoa/`, so Astro `base: '/stoa/'`.
5. **README:** Slim to a landing page; remove the embedded release notes (point to CHANGELOG + Releases).

## Non-goals (YAGNI)

- Versioned docs (v0.4 vs v0.5 browsable history).
- Custom domain (can be added later: drop `base`, add a `CNAME`).
- Search beyond Starlight's built-in Pagefind.
- Auto-generating tool reference from the zod schemas (the hand-written `tool-reference.md` stays authoritative).

## 1. Project layout

A **standalone `site/` directory** at the repo root, with its own `package.json` and dependency tree. It is **not** part of the published npm package — `@stoa-mcp/cli`'s `files`/`prepublishOnly` (`tsc`) must not pick it up. The root build (`npm run build` → `tsc`) and the site build (`npm run build` inside `site/` → `astro build`) are independent.

```
site/
  package.json            # astro, @astrojs/starlight, sharp
  astro.config.mjs        # site, base, Starlight integration + sidebar
  tsconfig.json           # extends astro/tsconfigs/strict
  src/
    content/
      docs/               # the relocated markdown — single source of truth
        index.mdx         # landing/hero (Starlight splash template)
        getting-started/
        reference/
        coordination/
        operations/
        changelog.md      # link-out page (Releases + CHANGELOG); not duplicated content
      config.ts           # Starlight content collection schema (boilerplate)
  public/
    favicon.svg
    dashboard.png         # moved/copied from docs/img/dashboard.png
  .gitignore              # dist/, node_modules/, .astro/
```

The root `.gitignore` and `.npmignore`/`files` allowlist are checked so `site/` is excluded from the npm tarball.

## 2. Content mapping

User-facing docs move from `docs/*.md` into `site/src/content/docs/<group>/`. Frontmatter (`title`, optional `description`) is added per Starlight's schema. Cross-document links are rewritten from `docs/foo.md`-style to Starlight slugs (e.g. `/stoa/reference/tool-reference/` or root-relative `/reference/tool-reference`).

| Sidebar group | Source file | Destination |
|---|---|---|
| Getting started | `docs/installation.md` | `getting-started/installation.md` |
| Getting started | `docs/quickstart.md` | `getting-started/quickstart.md` |
| Getting started | `docs/common-workflows.md` | `getting-started/common-workflows.md` |
| Getting started | `docs/daily-habits.md` | `getting-started/daily-habits.md` |
| Tools & reference | `docs/tool-reference.md` | `reference/tool-reference.md` |
| Tools & reference | `docs/wait-for.md` | `reference/wait-for.md` |
| Tools & reference | `docs/claims.md` | `reference/claims.md` |
| Tools & reference | `docs/agent-memory.md` | `reference/agent-memory.md` |
| Coordination & agents | `docs/task-coordination.md` | `coordination/task-coordination.md` |
| Coordination & agents | `docs/training-program.md` | `coordination/training-program.md` |
| Coordination & agents | `docs/graph-viewer.md` | `coordination/graph-viewer.md` |
| Server & ops | `docs/server-mode.md` | `operations/server-mode.md` |
| Server & ops | `docs/manual-smoke-test.md` | `operations/manual-smoke-test.md` |
| Home | (new) | `index.mdx` |
| Changelog | (new) | `changelog.md` |

**Stay in place / excluded from the site:**
- `docs/superpowers/**` — internal specs/plans/dossiers.
- `docs/graph-viewer-followups.md` — internal TODO.
- `docs/README.md` — its index role is replaced by site navigation; reduced to a one-line in-repo pointer to the published site.
- `docs/img/` — `dashboard.png` is copied into `site/public/`; the original can remain for any in-repo references.

After relocation, the `docs/` folder retains only the internal material above. The implementation plan moves files with `git mv` to preserve history where practical.

## 3. Astro / Starlight configuration

`astro.config.mjs`:
- `site: 'https://brettnye.github.io'`, `base: '/stoa/'`.
- Starlight integration:
  - `title: 'Stoa'`.
  - `social`: GitHub → `https://github.com/BrettNye/stoa`.
  - `editLink.baseUrl`: `https://github.com/BrettNye/stoa/edit/main/site/`.
  - `favicon`.
  - Explicit `sidebar` matching the groups in §2 (ordering controlled, not autogenerated).
- Pagefind search is on by default — no extra config.

Internal links use root-relative or relative forms that Starlight resolves under `base`; the build's broken-link reporting is part of acceptance (§6).

## 4. Build & deploy (GitHub Pages via Actions)

New workflow `.github/workflows/deploy-docs.yml`, separate from the existing `ci.yml`:

- **Triggers:**
  - `pull_request` with `paths: ['site/**', '.github/workflows/deploy-docs.yml']` → **build only** (no deploy) to catch breakage on PRs.
  - `push` to `main` with the same `paths` → **build + deploy**.
  - `workflow_dispatch` → manual build + deploy.
- **Permissions:** `pages: write`, `id-token: write`, `contents: read`.
- **Concurrency:** group `pages`, cancel-in-progress false (don't cancel an in-flight deploy).
- **Steps:** checkout → `actions/setup-node` (Node 20, cache npm against `site/package-lock.json`) → `npm ci` in `site/` → `npm run build` (astro build → `site/dist`) → on deploy path only: `actions/configure-pages`, `actions/upload-pages-artifact` (`path: site/dist`), `actions/deploy-pages`.
- **One-time setup:** set the repo Pages source to "GitHub Actions" via `gh api -X POST repos/BrettNye/stoa/pages` (or PATCH with `build_type=workflow`). Performed as part of the work, not left to the user.

## 5. README slim-down

The README is reduced to a landing page:

- **Keep:** title + badges, "what it is" intro, install one-liner, a short (~6-line) tool overview, a prominent **📚 Documentation → https://brettnye.github.io/stoa/** callout near the top, a one-line server-mode pointer, license.
- **Remove:** the embedded `## v0.5 / v0.4 / v0.3` release-notes sections. They are already in `CHANGELOG.md` and GitHub Releases. A short "Changelog" line links to Releases.
- **Repoint:** existing `docs/...md` relative links that survive in the README now point to the published site URLs (or are dropped in favor of the single Documentation callout).

`CHANGELOG.md` remains the canonical in-repo changelog and is unchanged by this work.

## 6. Testing & acceptance

- `npm ci && npm run build` inside `site/` succeeds locally and in CI.
- The Astro build reports **no broken internal links** across the relocated docs (link rewrites complete).
- The deploy workflow runs green on `main` and the site is reachable at `https://brettnye.github.io/stoa/` with working navigation, search, and the dashboard image.
- Root `npm run build` (`tsc`) and `npm test` are unaffected (the site is isolated); the published npm tarball does not include `site/`.
- README renders as a concise landing page with a working Documentation link and no embedded release notes.

## 7. Risks / notes

- **Base-path link breakage** is the main risk; mitigated by the build's broken-link reporting and by using Starlight-resolved link forms rather than hardcoded `/stoa/...` paths where possible.
- **Pages first-enable** can lag; the one-time source setting and the first `workflow_dispatch` run confirm it.
- **Windows/CI parity:** the site build is pure Node/Astro (no symlinks), so local Windows and Linux CI behave the same.
