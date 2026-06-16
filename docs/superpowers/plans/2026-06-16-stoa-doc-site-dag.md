---
title: stoa-doc-site
created: 2026-06-16
---

```mermaid
flowchart TD
    task-scaffold["task-scaffold: Starlight project skeleton<br/>files: site/astro.config.mjs +4 more"]
    task-landing["task-landing: home page + assets<br/>files: site/src/content/docs/index.mdx +2 more"]
    task-content-getting-started["task-content-getting-started: getting-started docs<br/>files: site/src/content/docs/getting-started/ +3 more"]
    task-content-tool-reference["task-content-tool-reference: tool-reference doc<br/>files: site/src/content/docs/reference/tool-reference.md"]
    task-content-reference-rest["task-content-reference-rest: wait-for/claims/agent-memory<br/>files: site/src/content/docs/reference/ +2 more"]
    task-content-coordination["task-content-coordination: coordination/agent docs<br/>files: site/src/content/docs/coordination/ +2 more"]
    task-content-operations["task-content-operations: server-mode/smoke-test<br/>files: site/src/content/docs/operations/ +1 more"]
    task-deploy-workflow["task-deploy-workflow: GH Pages CI<br/>files: .github/workflows/deploy-docs.yml"]
    task-readme["task-readme: slim README to landing<br/>files: README.md"]
    task-docs-cleanup["task-docs-cleanup: retire relocated originals<br/>files: docs/*.md (relocated) + docs/README.md"]
    task-audit-accuracy["task-audit-accuracy: docs-vs-code accuracy audit<br/>files: docs/superpowers/dossiers/2026-06-16-doc-site-accuracy-audit.md"]
    task-audit-standards["task-audit-standards: site standards/build audit<br/>files: docs/superpowers/dossiers/2026-06-16-doc-site-standards-audit.md"]

    task-scaffold --> task-landing
    task-scaffold --> task-content-getting-started
    task-scaffold --> task-content-tool-reference
    task-scaffold --> task-content-reference-rest
    task-scaffold --> task-content-coordination
    task-scaffold --> task-content-operations
    task-scaffold --> task-deploy-workflow

    task-content-getting-started --> task-docs-cleanup
    task-content-tool-reference --> task-docs-cleanup
    task-content-reference-rest --> task-docs-cleanup
    task-content-coordination --> task-docs-cleanup
    task-content-operations --> task-docs-cleanup

    task-content-getting-started --> task-audit-accuracy
    task-content-tool-reference --> task-audit-accuracy
    task-content-reference-rest --> task-audit-accuracy
    task-content-coordination --> task-audit-accuracy
    task-content-operations --> task-audit-accuracy

    task-landing --> task-audit-standards
    task-content-getting-started --> task-audit-standards
    task-content-tool-reference --> task-audit-standards
    task-content-reference-rest --> task-audit-standards
    task-content-coordination --> task-audit-standards
    task-content-operations --> task-audit-standards
    task-deploy-workflow --> task-audit-standards
    task-readme --> task-audit-standards

    classDef done fill:#90ee90,stroke:#333
    classDef ready fill:#fffacd,stroke:#333
    classDef running fill:#87ceeb,stroke:#333
    classDef failed fill:#ffb6c1,stroke:#333
    classDef skipped fill:#d3d3d3,stroke:#333,stroke-dasharray: 5 5
```

## Context

Implements `docs/superpowers/specs/2026-06-16-stoa-doc-site-design.md`: a standalone
Astro Starlight documentation site under `site/`, deployed to GitHub Pages
(`https://brettnye/github.io/stoa/`, base `/stoa/`) via CI, latest-only, with the
user-facing docs relocated out of `docs/` as the single source of truth and the
README slimmed to a landing page.

**Code-grounding is a first-class requirement (user directive).** Every relocated
doc must be verified against the actual implementation — tool names against
`src/tools/index.ts` (`allTools`), `mode`/`surface` values and field names against
each tool's zod schema in `src/tools/*.ts`, and CLI flags against `src/cli/` /
`src/bin.ts`. No claim survives on assumption. Each content task carries this as
acceptance criteria (the per-task spec reviewer enforces it), and a dedicated
`task-audit-accuracy` re-verifies holistically afterward. `task-audit-standards`
separately verifies the site build, link integrity, base-path correctness, CI
workflow, and npm-tarball isolation.

**Decomposition shape.** `task-scaffold` stands up the `site/` project (its config
defines the sidebar via per-directory `autogenerate`, so content tasks need only
drop files into the right group dir with a `sidebar.order` in frontmatter — no
separate sidebar-wiring task). The five content tasks and `task-deploy-workflow`
fan out from the scaffold; `task-landing` and `task-readme` are near-independent.
`task-docs-cleanup` retires the relocated originals only after every content task
lands. The two audit tasks are the final gates. `task-content-tool-reference` is
split out alone because `tool-reference.md` is the largest and most
drift-prone doc post-consolidation.

Files NOT touched: `docs/superpowers/**`, `docs/graph-viewer-followups.md` (internal),
and the root project's `package.json`/`tsconfig.json`/`src/**` (the site is isolated;
`@stoa-mcp/cli` and its `tsc` build are unaffected).

## Tasks

## Task: Starlight project skeleton

```yaml
id: task-scaffold
depends_on: []
files:
  - site/package.json
  - site/tsconfig.json
  - site/.gitignore
  - site/astro.config.mjs
  - site/src/content/config.ts
status: pending
```

Stand up the standalone Astro Starlight project under `site/`, isolated from the
root `@stoa-mcp/cli` package. The Starlight config sets `site`/`base`, title,
GitHub social + edit links, and a sidebar built from per-directory `autogenerate`
groups plus an external Changelog link to GitHub Releases. Sidebar groups map to
the content subdirectories the content tasks will populate.

## Implementation

```javascript
// site/astro.config.mjs
import { defineConfig } from 'astro/config';
import starlight from '@astrojs/starlight';

export default defineConfig({
  site: 'https://brettnye.github.io',
  base: '/stoa/',
  integrations: [
    starlight({
      title: 'Stoa',
      social: { github: 'https://github.com/BrettNye/stoa' },
      editLink: { baseUrl: 'https://github.com/BrettNye/stoa/edit/main/site/' },
      sidebar: [
        { label: 'Getting started', autogenerate: { directory: 'getting-started' } },
        { label: 'Tools & reference', autogenerate: { directory: 'reference' } },
        { label: 'Coordination & agents', autogenerate: { directory: 'coordination' } },
        { label: 'Server & ops', autogenerate: { directory: 'operations' } },
        { label: 'Changelog ↗', link: 'https://github.com/BrettNye/stoa/releases' },
      ],
    }),
  ],
});
```

```jsonc
// site/package.json — declares the site's own deps (NOT added to root package.json)
{
  "name": "stoa-docs",
  "private": true,
  "type": "module",
  "scripts": { "dev": "astro dev", "build": "astro build", "preview": "astro preview" },
  "dependencies": { "astro": "^4", "@astrojs/starlight": "^0.30", "sharp": "^0.33" }
}
```

```typescript
// site/src/content/config.ts
import { defineCollection } from 'astro:content';
import { docsSchema } from '@astrojs/starlight/schema';
export const collections = { docs: defineCollection({ schema: docsSchema() }) };
```

```bash
# minimum-viable verification — fails until the skeleton builds
cd site && npm install && npm run build   # astro build must exit 0 and emit site/dist/
```

## Acceptance criteria

- `cd site && npm install && npm run build` exits 0 and emits `site/dist/` (an empty-content build is acceptable at this task; content arrives in later tasks).
- `astro.config.mjs` sets `site: 'https://brettnye.github.io'` and `base: '/stoa/'`; sidebar has the four `autogenerate` groups (`getting-started`, `reference`, `coordination`, `operations`) plus the external Changelog link.
- `site/.gitignore` ignores `dist/`, `node_modules/`, `.astro/`.
- The root `npm run build` (`tsc`) and `npm test` still pass unchanged; the root `package.json` is NOT modified.

Test file: `site/` build is the test (no unit-test file; the `astro build` exit code + `site/dist/` presence is the acceptance probe in the Implementation block).

## Task: site landing page

```yaml
id: task-landing
depends_on: [task-scaffold]
files:
  - site/src/content/docs/index.mdx
  - site/public/favicon.svg
  - site/public/dashboard.png
status: pending
```

Author the Starlight splash landing page (hero + quick links into the four
sidebar groups) and place the static assets. The dashboard screenshot is copied
from `docs/img/dashboard.png`; the favicon is a simple SVG.

## Implementation

```mdx
---
title: Stoa
description: Markdown-vault memory for any MCP-speaking AI assistant.
template: splash
hero:
  tagline: A folder of markdown on your disk, turned into searchable memory for your AI assistant.
  actions:
    - { text: Get started, link: /stoa/getting-started/installation/, icon: right-arrow }
    - { text: View on GitHub, link: https://github.com/BrettNye/stoa, icon: external }
---

import { CardGrid, Card } from '@astrojs/starlight/components';

<CardGrid>
  <Card title="Getting started" icon="rocket">Install, quickstart, daily habits.</Card>
  <Card title="Tools & reference" icon="open-book">All 43 `vault_*` tools, wait-for, claims.</Card>
  <Card title="Coordination & agents" icon="puzzle">Tasks, training program, graph viewer.</Card>
  <Card title="Server & ops" icon="setting">HTTP server mode, smoke test.</Card>
</CardGrid>
```

```bash
# verification — fails until the landing page + assets exist and build
test -f site/public/dashboard.png && test -f site/public/favicon.svg
cd site && npm run build   # exit 0; dist/index.html generated from index.mdx
```

## Acceptance criteria

- `site/src/content/docs/index.mdx` uses `template: splash` with a hero whose primary action links to `/stoa/getting-started/installation/`.
- `site/public/dashboard.png` is the dashboard screenshot (copied from `docs/img/dashboard.png`); `site/public/favicon.svg` exists.
- `cd site && npm run build` exits 0 and produces `site/dist/index.html`.

Test file: `site/` build is the test (acceptance probe in the Implementation block).

## Task: getting-started docs

```yaml
id: task-content-getting-started
depends_on: [task-scaffold]
files:
  - site/src/content/docs/getting-started/installation.md
  - site/src/content/docs/getting-started/quickstart.md
  - site/src/content/docs/getting-started/common-workflows.md
  - site/src/content/docs/getting-started/daily-habits.md
status: pending
```

Relocate the four getting-started docs from `docs/` into the Starlight collection,
adding Starlight frontmatter (`title`, `description`, `sidebar.order`) and rewriting
cross-doc links to site slugs. Ground every CLI command and tool name shown against
the actual implementation — no assumed flags or names.

## Implementation

```markdown
---
title: Installation
description: Install Stoa and point it at a vault.
sidebar: { order: 1 }
---

<!-- body relocated from docs/installation.md, links rewritten to /stoa/... slugs -->
```

```bash
# code-grounding probe — every command/tool name shown must be real
# 1) no retired tool names anywhere in this group:
! grep -rEn 'vault_(wait-for-(any|all|many)|trainer-submit-(draft|move)|merge-(queue|record)|list-(invites|platform-profiles)|task-(create|list|update|claim)|channel-(post|tail)|real-skill-(register|refresh)|sync-(skills|agents))' site/src/content/docs/getting-started/
# 2) every `stoa <subcommand>` shown is a registered command in src/cli/ (spot-check against src/cli/index.ts / src/cli/commands/*.ts):
grep -rEoh 'stoa [a-z-]+' site/src/content/docs/getting-started/ | sort -u   # cross-check each against src/cli
```

## Acceptance criteria

- All four pages exist under `getting-started/` with valid Starlight frontmatter and `sidebar.order` 1–4 (installation, quickstart, common-workflows, daily-habits).
- Every `stoa <subcommand>` and `--flag` shown is verified against `src/cli/index.ts` / `src/cli/commands/*.ts` / `src/bin.ts`; any command or flag that no longer exists is corrected or removed.
- Every `vault_*` tool name shown exists in `allTools` (`src/tools/index.ts`); the retired-name grep probe returns no matches.
- All cross-document links resolve to site slugs (no `docs/*.md` relative links remain); `cd site && npm run build` reports no broken-link warnings for these pages.

Test file: code-grounding grep probes + `astro build` link check (in the Implementation block).

## Task: tool-reference doc

```yaml
id: task-content-tool-reference
depends_on: [task-scaffold]
files:
  - site/src/content/docs/reference/tool-reference.md
status: pending
```

Relocate `docs/tool-reference.md` and reconcile it tool-by-tool against the live
registry. This is the highest drift-risk doc post-consolidation: every entry,
`mode`/`surface` value, and field name must match the actual zod schema.

## Implementation

```markdown
---
title: Tool reference
description: Every vault_* MCP tool, its modes, and parameters.
sidebar: { order: 1 }
---

<!-- one entry per tool in allTools; modes/fields verified against src/tools/<tool>.ts -->
```

```bash
# code-grounding probe — the doc's tool set must equal the live registry
# Extract tool names documented vs the live allTools names and diff them:
node -e "import('./dist/tools/index.js').then(m=>console.log(m.allTools.map(t=>t.name).sort().join('\n')))" > /tmp/live-tools.txt  # build first
grep -oE 'vault_[a-z-]+' site/src/content/docs/reference/tool-reference.md | sort -u > /tmp/doc-tools.txt
diff /tmp/live-tools.txt /tmp/doc-tools.txt   # must be empty (every live tool documented, no ghost tools)
```

## Acceptance criteria

- The set of `vault_*` names documented equals `allTools.map(t => t.name)` exactly (no missing tools, no documented-but-nonexistent tools) — verified by the diff probe (built from `src/tools/index.ts`).
- For each consolidated tool, the documented `mode`/`surface` values and per-mode field names match that tool's zod `inputSchema` in `src/tools/<tool>.ts` (e.g. `vault_sync` documents `surface: skills|agents`, `repo_path`, `runtime`, `mode`; `vault_task` documents `mode: create|list|update|claim`).
- No retired tool name appears; cross-doc links resolve to site slugs; `astro build` reports no broken-link warnings for this page.

Test file: tool-set diff probe + schema cross-check (in the Implementation block).

## Task: remaining reference docs

```yaml
id: task-content-reference-rest
depends_on: [task-scaffold]
files:
  - site/src/content/docs/reference/wait-for.md
  - site/src/content/docs/reference/claims.md
  - site/src/content/docs/reference/agent-memory.md
status: pending
```

Relocate the three remaining reference docs, grounding each against its backing
tool: `wait-for` modes against `src/tools/wait-for.ts`, claims against
`src/tools/claim.ts` / `src/tools/list-claims.ts`, agent-memory against
`src/tools/agent-memory.ts`.

## Implementation

```markdown
---
title: wait-for — push primitives
description: vault_wait-for over the local FS-watch event bus.
sidebar: { order: 2 }
---

<!-- vault_wait-for mode: next|any|all|many — verified against src/tools/wait-for.ts -->
```

```bash
# code-grounding probe
# wait-for modes documented must match the enum in src/tools/wait-for.ts:
grep -oE 'mode: *"?(next|any|all|many)"?' site/src/content/docs/reference/wait-for.md | sort -u
grep -oE 'z\.enum\(\["next", *"any", *"all", *"many"\]\)' src/tools/wait-for.ts   # source of truth
! grep -rEn 'vault_(channel-(post|tail)|task-(create|list|update|claim))' site/src/content/docs/reference/
```

## Acceptance criteria

- `wait-for.md` documents `mode: next|any|all|many` matching the enum in `src/tools/wait-for.ts`; the per-mode `filter`/`filters`/`max` requirements match the schema.
- `claims.md` claim shape, statuses, and any tool references are verified against `src/tools/claim.ts` / `src/tools/list-claims.ts`; `agent-memory.md` against `src/tools/agent-memory.ts`.
- All three pages have valid frontmatter + `sidebar.order`; no retired tool names; links resolve to site slugs; `astro build` no broken-link warnings for these pages.

Test file: per-doc grep cross-checks against the backing tool source (in the Implementation block).

## Task: agent coordination docs

```yaml
id: task-content-coordination
depends_on: [task-scaffold]
files:
  - site/src/content/docs/coordination/task-coordination.md
  - site/src/content/docs/coordination/training-program.md
  - site/src/content/docs/coordination/graph-viewer.md
status: pending
```

Relocate the coordination/agent docs, grounding task lifecycle against
`src/tools/task.ts`, the training-program sync/submit flows against
`src/tools/sync.ts` and `src/tools/trainer-submit.ts`, and the graph viewer against
its actual CLI/UI entry point.

## Implementation

```markdown
---
title: Task coordination
description: The vault_task queue and claim lifecycle.
sidebar: { order: 1 }
---

<!-- vault_task mode: create|list|update|claim; mode-aware scope — verified against src/tools/task.ts -->
```

```bash
# code-grounding probe
# task modes + sync surface documented must match source enums:
grep -oE 'mode: *"?(create|list|update|claim)"?' site/src/content/docs/coordination/task-coordination.md | sort -u
grep -oE 'surface: *"?(skills|agents)"?' site/src/content/docs/coordination/training-program.md | sort -u
! grep -rEn 'vault_(task-(create|list|update|claim)|sync-(skills|agents))' site/src/content/docs/coordination/
```

## Acceptance criteria

- `task-coordination.md` documents `vault_task` with `mode: create|list|update|claim` and the mode-aware scope (`tasks/<id>` for update/claim, `wikis/<wiki>` for create/list) matching `src/tools/task.ts`.
- `training-program.md` references `vault_sync` (`surface: skills|agents`, `repo_path`/`runtime`) and `vault_trainer-submit` (`mode: draft|move`) consistent with `src/tools/sync.ts` and `src/tools/trainer-submit.ts`.
- `graph-viewer.md` describes the actual launch path (verified against the graph viewer command/UI in `src/cli` / `viewer/`); no retired tool names; links resolve; `astro build` no broken-link warnings for these pages.

Test file: per-doc grep cross-checks against `task.ts`/`sync.ts`/`trainer-submit.ts` (in the Implementation block).

## Task: operations docs

```yaml
id: task-content-operations
depends_on: [task-scaffold]
files:
  - site/src/content/docs/operations/server-mode.md
  - site/src/content/docs/operations/manual-smoke-test.md
status: pending
```

Relocate the operations docs, grounding the `serve`/`mint-token`/`init` CLI flags
and the scope-token grammar against the actual transport/auth implementation —
critical because v0.5 changed scope-token names (`vault_task-claim:` →
`vault_task:`).

## Implementation

```markdown
---
title: Server mode
description: Run Stoa as an HTTP MCP server with bearer-auth capability scoping.
sidebar: { order: 1 }
---

<!-- serve/mint-token flags verified against src/cli; scope grammar against src/transport auth -->
```

```bash
# code-grounding probe
# every scope string shown must use a live tool name (no retired names in scope tokens):
grep -oE 'vault_[a-z-]+:[a-z*/-]+' site/src/content/docs/operations/server-mode.md | sort -u
! grep -rEn 'vault_(task-(claim|update|create|list)|channel-(post|tail)|sync-(skills|agents)):' site/src/content/docs/operations/
# mint-token / serve flags shown must exist in the CLI:
grep -oE 'stoa (serve|mint-token|init)[^\n]*' site/src/content/docs/operations/server-mode.md
```

## Acceptance criteria

- `server-mode.md` `stoa serve` / `stoa mint-token` / `stoa init` flags match the actual command definitions (`src/cli` / `src/bin.ts`); env-var names (`STOA_VAULT_PATH`, `STOA_TOKEN_SIGNING_SECRET`, etc.) match the code.
- Every scope token shown uses a current tool name (e.g. `vault_task:tasks/<id>`, not `vault_task-claim:tasks/<id>`); the retired-scope grep probe returns no matches.
- `manual-smoke-test.md` steps reference current commands/tool names; both pages have valid frontmatter + `sidebar.order`; links resolve; `astro build` no broken-link warnings for these pages.

Test file: scope-token + CLI-flag grep cross-checks against `src/cli` / `src/transport` (in the Implementation block).

## Task: GitHub Pages deploy workflow

```yaml
id: task-deploy-workflow
depends_on: [task-scaffold]
files:
  - .github/workflows/deploy-docs.yml
status: pending
is_wiring_task: true
```

Wire the GitHub Pages deploy via Actions: build on PRs touching `site/**`,
build + deploy on push to `main` (and manual dispatch). Separate from the existing
`ci.yml`. Also enables the repo Pages source to "GitHub Actions" as a one-time
setup step.

## Acceptance criteria

- `.github/workflows/deploy-docs.yml` triggers on: `pull_request` with `paths: ['site/**', '.github/workflows/deploy-docs.yml']` (build only); `push` to `main` with the same paths (build + deploy); `workflow_dispatch`.
- Permissions include `pages: write`, `id-token: write`, `contents: read`; a `concurrency` group `pages` is set.
- Build job: checkout → `actions/setup-node` (Node 20, cache npm against `site/package-lock.json`) → `npm ci` in `site/` → `npm run build`; deploy job (push/dispatch only): `configure-pages` → `upload-pages-artifact` (`path: site/dist`) → `deploy-pages`.
- The repo Pages source is set to "GitHub Actions" (via `gh api`); a `workflow_dispatch` run deploys green and the site loads at `https://brettnye.github.io/stoa/`.

Test file: workflow YAML is validated by a real run (the `workflow_dispatch` green deploy is the acceptance probe; verified in `task-audit-standards`).

## Task: slim README to a landing page

```yaml
id: task-readme
depends_on: []
files:
  - README.md
status: pending
```

Reduce the README to a landing page and remove the embedded v0.3/v0.4/v0.5 release
notes (now covered by `CHANGELOG.md` + GitHub Releases), adding a prominent link to
the published doc site.

## Implementation

```markdown
# Stoa
[badges]

**What it is.** <one-paragraph intro, unchanged from current.>

📚 **Full documentation → https://brettnye.github.io/stoa/**

## Install
<install one-liner>

## Tools
<~6-line overview> — full reference in the docs site.

## Changelog
See [Releases](https://github.com/BrettNye/stoa/releases) and [CHANGELOG.md](CHANGELOG.md).

## License
FSL-1.1-MIT
```

```bash
# verification — release-note sections gone, doc-site link present
! grep -nE '^## v0\.(3|4|5)' README.md            # embedded release notes removed
grep -qF 'https://brettnye.github.io/stoa/' README.md   # documentation link present
```

## Acceptance criteria

- README no longer contains the `## v0.5` / `## v0.4` / `## v0.3` embedded release-note sections (grep probe returns no matches).
- README contains a prominent `https://brettnye.github.io/stoa/` documentation link near the top and a Changelog pointer to Releases + `CHANGELOG.md`.
- README retains: title + badges, what-it-is intro, install one-liner, short tool overview, server-mode pointer, license. `CHANGELOG.md` is unchanged.

Test file: README grep probes (in the Implementation block).

## Task: retire relocated doc originals

```yaml
id: task-docs-cleanup
depends_on: [task-content-getting-started, task-content-tool-reference, task-content-reference-rest, task-content-coordination, task-content-operations]
files:
  - docs/installation.md
  - docs/quickstart.md
  - docs/common-workflows.md
  - docs/daily-habits.md
  - docs/tool-reference.md
  - docs/wait-for.md
  - docs/claims.md
  - docs/agent-memory.md
  - docs/task-coordination.md
  - docs/training-program.md
  - docs/graph-viewer.md
  - docs/server-mode.md
  - docs/manual-smoke-test.md
  - docs/README.md
status: pending
```

After all content has been relocated and audited into the site, remove the 13
relocated originals from `docs/` and reduce `docs/README.md` to a one-line pointer
to the published site. Internal docs (`docs/superpowers/**`,
`docs/graph-viewer-followups.md`) are intentionally left in place.

## Implementation

```bash
# remove the relocated originals (content now lives in site/src/content/docs/)
git rm docs/installation.md docs/quickstart.md docs/common-workflows.md docs/daily-habits.md \
       docs/tool-reference.md docs/wait-for.md docs/claims.md docs/agent-memory.md \
       docs/task-coordination.md docs/training-program.md docs/graph-viewer.md \
       docs/server-mode.md docs/manual-smoke-test.md
```

```markdown
<!-- docs/README.md — reduced to a pointer -->
# Stoa docs

User-facing documentation now lives at **https://brettnye.github.io/stoa/**
(source under `site/src/content/docs/`). This folder retains only internal
design material under `docs/superpowers/`.
```

## Acceptance criteria

- The 13 relocated originals no longer exist under `docs/` (only their `site/` copies remain).
- `docs/README.md` is a one-line pointer to the published site + `site/src/content/docs/`.
- `docs/superpowers/**` and `docs/graph-viewer-followups.md` are untouched.
- A repo-wide grep confirms no remaining link points at a removed `docs/<name>.md` from within tracked Markdown that ships (README/site) — broken internal references are fixed or were already repointed.

Test file: post-removal existence + grep probes (in the Implementation block).

## Task: documentation accuracy audit (docs vs code)

```yaml
id: task-audit-accuracy
depends_on: [task-content-getting-started, task-content-tool-reference, task-content-reference-rest, task-content-coordination, task-content-operations]
files:
  - docs/superpowers/dossiers/2026-06-16-doc-site-accuracy-audit.md
status: pending
```

Holistic re-verification that every claim in the relocated docs is grounded in the
actual implementation — independent of the per-content-task checks. Produces a
written audit report; any drift found is recorded as a finding for follow-up.

## Implementation

```bash
# build the project so the live registry is importable, then cross-check the whole site
npm run build                                   # root tsc → dist/
cd site && npm run build && cd ..               # site must build clean (link integrity)

# (1) every vault_* token across the WHOLE site is a live tool name:
grep -rhoE 'vault_[a-z-]+' site/src/content/docs/ | sort -u > /tmp/site-tools.txt
node -e "import('./dist/tools/index.js').then(m=>console.log(m.allTools.map(t=>t.name).sort().join('\n')))" > /tmp/live-tools.txt
comm -23 /tmp/site-tools.txt /tmp/live-tools.txt   # tokens in docs but NOT in registry → findings
# (2) no retired names anywhere:
grep -rEn 'vault_(wait-for-(any|all|many)|trainer-submit-(draft|move)|merge-(queue|record)|list-(invites|platform-profiles)|task-(create|list|update|claim)|channel-(post|tail)|real-skill-(register|refresh)|sync-(skills|agents))' site/src/content/docs/ || true
```

```markdown
<!-- docs/superpowers/dossiers/2026-06-16-doc-site-accuracy-audit.md (report skeleton) -->
# Doc-site accuracy audit — 2026-06-16
## Method
Tool names cross-checked vs `allTools`; modes/fields vs each `src/tools/*.ts` schema; CLI flags vs `src/cli`.
## Findings
- <PASS, or itemized drift: doc, claim, source-of-truth, correction needed>
## Verdict
PASS | FAIL (with finding count)
```

## Acceptance criteria

- The report at `docs/superpowers/dossiers/2026-06-16-doc-site-accuracy-audit.md` records, per doc, that tool names / `mode`-`surface` values / field names / CLI flags were cross-checked against the cited source files.
- The `comm -23` probe (documented tokens minus live registry) is empty, and the retired-name grep returns no matches — or every exception is itemized as a finding with the source-of-truth correction.
- The report ends with a `PASS`/`FAIL` verdict and a finding count; `FAIL` means at least one doc still asserts something the code contradicts.

Test file: the audit report itself + the cross-check probes (in the Implementation block).

## Task: site standards audit

```yaml
id: task-audit-standards
depends_on: [task-landing, task-content-getting-started, task-content-tool-reference, task-content-reference-rest, task-content-coordination, task-content-operations, task-deploy-workflow, task-readme]
status: pending
files:
  - docs/superpowers/dossiers/2026-06-16-doc-site-standards-audit.md
```

Verify the site meets engineering standards: clean build, no broken internal
links, correct base path, valid CI workflow, npm-tarball isolation, and Starlight
best practices. Produces a written audit report.

## Implementation

```bash
# (1) clean build + link integrity (Astro/Starlight warn on broken internal links):
cd site && npm ci && npm run build 2>&1 | tee /tmp/build.log; cd ..
! grep -iE 'broken|warn.*link|could not resolve' /tmp/build.log   # no link warnings
# (2) base-path correctness — emitted asset/link hrefs are under /stoa/:
grep -roE 'href="/stoa/' site/dist/index.html | head   # base applied
# (3) npm-tarball isolation — site/ NOT shipped in the published package:
npm pack --dry-run 2>&1 | grep -q 'site/' && echo 'FAIL: site/ in tarball' || echo 'ok: site excluded'
# (4) root build unaffected:
npm run build && npm test --silent >/dev/null 2>&1 && echo 'root ok'
```

```markdown
<!-- docs/superpowers/dossiers/2026-06-16-doc-site-standards-audit.md (report skeleton) -->
# Doc-site standards audit — 2026-06-16
## Checks
- Build clean / no broken links · base path /stoa/ · CI workflow triggers+perms · npm tarball excludes site/ · root build+tests unaffected · Starlight config best practices
## Findings
- <PASS, or itemized issue + fix>
## Verdict
PASS | FAIL
```

## Acceptance criteria

- `cd site && npm ci && npm run build` is clean with no broken-link warnings; emitted HTML uses the `/stoa/` base for internal links/assets.
- `npm pack --dry-run` from the repo root does NOT include `site/`; the root `npm run build` (`tsc`) and `npm test` pass unchanged.
- `deploy-docs.yml` is checked for correct triggers, `pages`/`id-token` permissions, and a concurrency group; Starlight config (title, social, editLink, sidebar groups) follows documented conventions.
- The report at `docs/superpowers/dossiers/2026-06-16-doc-site-standards-audit.md` lists each check with PASS/FAIL and ends with an overall verdict.

Test file: the standards report + the build/pack/CI probes (in the Implementation block).
