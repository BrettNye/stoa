---
title: bridge-stoa
created: 2026-07-29
default_model_hint: standard
---

```mermaid
flowchart TD
    task-lock-path["task-lock-path: canonical lock-path form<br/>files: src/core/lock-path.ts +1 more"]:::done
    task-four-section["task-four-section: four-section format module<br/>files: src/core/four-section.ts +1 more"]:::done
    task-pangolin-bundle["task-pangolin-bundle: bundle + blob reader<br/>files: src/core/pangolin-bundle.ts +1 more"]:::done
    task-tasks-body-field["task-tasks-body-field: CreateTaskInput.body<br/>files: src/core/tasks.ts +1 more"]:::done
    task-follow-up-plan["task-follow-up-plan: build follow-up plan.json<br/>files: src/core/follow-up-plan.ts +1 more"]:::done
    task-cli-import["task-cli-import: task-import command<br/>files: src/cli/commands/task-import.ts"]:::done
    task-cli-materialize["task-cli-materialize: task-materialize command<br/>files: src/cli/commands/task-materialize.ts"]:::done
    task-cli-close["task-cli-close: task-close command<br/>files: src/cli/commands/task-close.ts"]:::done
    task-cli-register["task-cli-register: register three commands<br/>files: src/cli/index.ts"]:::done

    task-lock-path --> task-follow-up-plan
    task-four-section --> task-follow-up-plan
    task-lock-path --> task-cli-import
    task-four-section --> task-cli-import
    task-pangolin-bundle --> task-cli-import
    task-tasks-body-field --> task-cli-import
    task-follow-up-plan --> task-cli-materialize
    task-pangolin-bundle --> task-cli-close
    task-cli-import --> task-cli-register
    task-cli-materialize --> task-cli-register
    task-cli-close --> task-cli-register

    classDef done fill:#90ee90,stroke:#333
    classDef ready fill:#fffacd,stroke:#333
    classDef running fill:#87ceeb,stroke:#333
    classDef failed fill:#ffb6c1,stroke:#333
    classDef skipped fill:#d3d3d3,stroke:#333,stroke-dasharray: 5 5
```

## Context

Child 1 of the **DAG plan → Pangolin orch bridge** charter (order 1 of 2). The
charter lives in the sibling repo at
`parallel-dag-execution/docs/superpowers/plans/2026-07-29-dag-pangolin-bridge-charter.md`;
the driving spec is
`parallel-dag-execution/docs/superpowers/specs/2026-07-29-dag-pangolin-bridge-design.md`.

This child builds the stoa half: four pure core modules behind three thin CLI
commands. It makes two cross-repo contracts executable — the canonical lock-path
form (Charter C2) and the `outputs/concerns` four-section envelope (Charter C1) —
so the plugin child, which ships second, is written against tested code rather
than prose.

**Repo conventions this plan follows:**
- CLI command files are thin wrappers: parse flags, call a `src/core/` function,
  format output. Reference implementations: `src/cli/commands/task-list.ts` and
  `src/cli/commands/task-create.ts`.
- Tests are colocated with source as `*.test.ts` (vitest). Reference:
  `src/core/tasks.test.ts`.
- Relative imports carry the `.js` extension; node builtins use the `node:` prefix.

**Accepted partial state:** when this plan completes, the three commands have no
producer feeding them. They are inert until the plugin child ships the converter
and the concern emission. That is expected, not a defect.

**Out of scope here:** everything in the plugin repo — the converter skill, the
two `pangolin-setup.sh` capabilities, and `agents/dag-implementer.md`.

## Tasks

## Task: canonical lock-path form

```yaml
id: task-lock-path
depends_on: []
files:
  - src/core/lock-path.ts
  - src/core/lock-path.test.ts
status: done
```

Pure string module owning the single definition of a canonical resource-lock
path. Pangolin matches lock keys by exact set membership, so two spellings of one
path produce a lock that silently never contends — this module is the guard
against that failure.

## Implementation

```typescript
// src/core/lock-path.ts

/** True when `p` contains a glob metacharacter. Globs can never be lock keys. */
export function hasGlob(p: string): boolean {
  return /[*?[]/.test(p);
}

/**
 * Canonical form: no leading `./`, forward slashes only, no repeated slashes,
 * no trailing slash, not absolute. Idempotent — canonicalize(canonicalize(x)) === canonicalize(x).
 * Throws on a glob or an absolute path; those are refusals, not repairs.
 */
export function canonicalizeLockPath(p: string): string {
  if (hasGlob(p)) throw new Error(`lock path contains a glob: ${p}`);
  let out = p.replace(/\\/g, "/");
  if (/^\/|^[A-Za-z]:\//.test(out)) throw new Error(`lock path is absolute: ${p}`);
  out = out.replace(/^(\.\/)+/, "");
  out = out.replace(/\/{2,}/g, "/");
  out = out.replace(/\/+$/, "");
  if (out.length === 0) throw new Error(`lock path is empty after canonicalization: ${p}`);
  return out;
}

/** True when `p` is already exactly its canonical form. Used by the plugin-side converter contract. */
export function isCanonical(p: string): boolean {
  try {
    return canonicalizeLockPath(p) === p;
  } catch {
    return false;
  }
}
```

```typescript
// src/core/lock-path.test.ts
import { describe, it, expect } from "vitest";
import { canonicalizeLockPath, isCanonical, hasGlob } from "./lock-path.js";

describe("canonicalizeLockPath", () => {
  it("maps every equivalent spelling to a byte-identical string", () => {
    const expected = "src/core/scope-hash.ts";
    for (const variant of [
      "src/core/scope-hash.ts",
      "./src/core/scope-hash.ts",
      ".//src/core/scope-hash.ts",
      "src//core/scope-hash.ts",
      "src\\core\\scope-hash.ts",
      "src/core/scope-hash.ts/",
    ]) {
      expect(canonicalizeLockPath(variant)).toBe(expected);
    }
  });

  it("rejects a glob rather than repairing it", () => {
    expect(() => canonicalizeLockPath("src/**/*.ts")).toThrow(/glob/);
  });
});
```

## Acceptance criteria

- `canonicalizeLockPath` maps all six spellings in the test above to the exact
  string `src/core/scope-hash.ts` — byte-identical, compared with `toBe`.
- Canonical form is, per Charter §C2: no leading `./`; forward slashes only; no
  repeated slashes; no trailing slash; not absolute; no `*`, `?`, or `[`.
- `canonicalizeLockPath` is idempotent: for each of the six variants,
  `canonicalizeLockPath(canonicalizeLockPath(v)) === canonicalizeLockPath(v)`.
- `canonicalizeLockPath("src/**/*.ts")` throws an error whose message contains
  `glob`; it does not silently strip or rewrite the pattern.
- `canonicalizeLockPath("/abs/path.ts")` and `canonicalizeLockPath("C:/abs/path.ts")`
  both throw an error whose message contains `absolute`.
- `hasGlob` returns `true` for each of `*`, `?`, `[` appearing anywhere in the
  input, and `false` for a path containing none of them.
- `isCanonical` returns `true` for `src/core/scope-hash.ts` and `false` for each
  of the other five variants and for both glob and absolute inputs.

Test file: `src/core/lock-path.test.ts`.

## Task: four-section format module

```yaml
id: task-four-section
depends_on: []
files:
  - src/core/four-section.ts
  - src/core/four-section.test.ts
status: done
```

Owns the one definition of the four-section task format — rendering a concern
record into a markdown body, and parsing that body back into its sections.
Render and parse are inverses of a single format; keeping them in one module is
what stops the emitter and the consumer from drifting.

## Implementation

```typescript
// src/core/four-section.ts

/** One concern as emitted in the `outputs/concerns` envelope (Charter C1). */
export interface Concern {
  title: string;
  files: string[];
  scope: string;
  out_of_scope: string;
  verification: string;
}

/** The versioned envelope written to `outputs/concerns`. */
export interface ConcernsEnvelope {
  schemaVersion: 1;
  concerns: Concern[];
}

export const CONCERNS_SCHEMA_VERSION = 1;

/** Validate an unknown parsed blob as a ConcernsEnvelope. Returns [] of errors; empty = valid. */
export function validateEnvelope(v: unknown): string[] {
  const errs: string[] = [];
  const e = v as Partial<ConcernsEnvelope> | null;
  if (!e || typeof e !== "object") return ["envelope is not an object"];
  if (e.schemaVersion !== CONCERNS_SCHEMA_VERSION)
    errs.push(`unsupported schemaVersion ${String(e.schemaVersion)} (expected ${CONCERNS_SCHEMA_VERSION})`);
  if (!Array.isArray(e.concerns)) errs.push("concerns must be an array");
  return errs;
}

/** Render a concern into the four-section markdown body stoa's readiness gate recognises. */
export function renderFourSection(c: Concern): string {
  return [
    `# ${c.title}`,
    ``,
    `## Scope`,
    c.scope,
    ``,
    `Files: ${c.files.join(", ")}`,
    ``,
    `## Out of scope`,
    c.out_of_scope,
    ``,
    `## Verification`,
    c.verification,
    ``,
  ].join("\n");
}

/** Extract a named `## ` section's body text. Returns "" when absent. */
export function parseFourSection(body: string, heading: string): string {
  const re = new RegExp(`^##\\s+${heading}\\s*$([\\s\\S]*?)(?=^##\\s|\\z)`, "im");
  const m = re.exec(body);
  return m ? m[1].trim() : "";
}
```

```typescript
// src/core/four-section.test.ts
import { describe, it, expect } from "vitest";
import { renderFourSection, parseFourSection, validateEnvelope } from "./four-section.js";
import { checkTaskReadiness } from "./task-readiness.js";

const concern = {
  title: "Split oversized scope-hash module",
  files: ["src/core/scope-hash.ts"],
  scope: "Extract the dimension helper into its own function.",
  out_of_scope: "Does not change the hash algorithm or its output.",
  verification: "scope-hash.test.ts passes and exports two functions.",
};

describe("four-section", () => {
  it("renders a body that satisfies the readiness gate", () => {
    expect(checkTaskReadiness(renderFourSection(concern))).toEqual({ ready: true });
  });

  it("round-trips each section back out", () => {
    const body = renderFourSection(concern);
    expect(parseFourSection(body, "Verification")).toContain("scope-hash.test.ts passes");
  });

  it("rejects an unknown schemaVersion instead of harvesting nothing", () => {
    expect(validateEnvelope({ schemaVersion: 2, concerns: [] })).toHaveLength(1);
  });
});
```

## Acceptance criteria

- `checkTaskReadiness(renderFourSection(c))` returns exactly `{ ready: true }`
  for the fixture concern above — i.e. the rendered body satisfies all four
  signals (`files`, `scope`, `out_of_scope`, `verification`) that
  `src/core/task-readiness.ts` checks.
- `renderFourSection` emits headings spelled exactly `## Scope`,
  `## Out of scope`, and `## Verification`, and includes every entry of
  `c.files` in the body text.
- `parseFourSection(body, "Verification")` returns the verification text with
  surrounding whitespace trimmed and without the heading line; the same holds
  for `"Scope"` and `"Out of scope"`.
- `parseFourSection(body, "Nonexistent")` returns the empty string rather than
  throwing.
- `validateEnvelope` returns an empty array for `{ schemaVersion: 1, concerns: [] }`
  and a non-empty array for `{ schemaVersion: 2, concerns: [] }`, for a non-object
  input, and for `concerns` that is not an array. Per Charter §C1 the only
  accepted `schemaVersion` is the literal `1`.

Test file: `src/core/four-section.test.ts`.

## Task: pangolin bundle and blob reader

```yaml
id: task-pangolin-bundle
depends_on: []
files:
  - src/core/pangolin-bundle.ts
  - src/core/pangolin-bundle.test.ts
status: done
```

The only module in stoa that knows pangolin's on-disk shapes: the audit-bundle
item list and the content-addressed blob path layout. Isolating it here keeps the
cross-project coupling in one auditable place and makes it swappable if storage
ever stops being local.

## Implementation

```typescript
// src/core/pangolin-bundle.ts
import { readFileSync } from "node:fs";
import { join } from "node:path";

/** One item as it appears in a pangolin audit export. */
export interface BundleItem {
  id: string;
  status: string;
  /** Absent when the item produced no patch — e.g. a dispatch that paused for input. */
  resultRef?: string;
  outputRefs?: Record<string, string>;
  /** Worker self-verify outcome. `passed: false` on a `done` item is "done-but-red". */
  verify?: { passed?: boolean };
}

/** Parse an audit bundle written by `pangolin orch audit --out`. */
export function readBundleItems(bundlePath: string): BundleItem[] {
  const raw = JSON.parse(readFileSync(bundlePath, "utf8")) as { items?: unknown };
  return Array.isArray(raw.items) ? (raw.items as BundleItem[]) : [];
}

/**
 * Map a content-addressed ref to its on-disk blob path.
 * `pangolin://<ns>/<type>/<name>/<hash>` -> `<root>/<ns>/<type>/<name>/<hash>.blob`
 * Returns null for a ref that is not in that form (e.g. a dispatch-record URI).
 */
export function resolveBlobPath(ref: string, storageRoot: string): string | null {
  const m = /^pangolin:\/\/([^/]+)\/([^/]+)\/([^/]+)\/([^/]+)$/.exec(ref);
  if (!m) return null;
  const [, ns, type, name, hash] = m;
  if ([ns, type, name, hash].some((s) => s === "." || s === "..")) return null;
  return join(storageRoot, ns, type, name, `${hash}.blob`);
}

/** Read a ref's bytes as UTF-8. Returns null when unresolvable or unreadable — never throws. */
export function readBlob(ref: string, storageRoot: string): string | null {
  const path = resolveBlobPath(ref, storageRoot);
  if (!path) return null;
  try {
    return readFileSync(path, "utf8");
  } catch {
    return null;
  }
}
```

```typescript
// src/core/pangolin-bundle.test.ts
import { describe, it, expect } from "vitest";
import { resolveBlobPath, readBundleItems } from "./pangolin-bundle.js";
import { mkdtempSync, writeFileSync } from "node:fs";
import { tmpdir } from "node:os";
import { join } from "node:path";

describe("pangolin-bundle", () => {
  it("maps a content-addressed ref to its blob path", () => {
    expect(resolveBlobPath("pangolin://ns/artifact/concerns/sha256:abc", "/root"))
      .toBe(join("/root", "ns", "artifact", "concerns", "sha256:abc.blob"));
  });

  it("returns null for a non-content-addressed ref", () => {
    expect(resolveBlobPath("pangolin://ns/dispatches/d-1", "/root")).toBeNull();
  });

  it("reads items out of an audit bundle", () => {
    const dir = mkdtempSync(join(tmpdir(), "bundle-"));
    const p = join(dir, "bundle.json");
    writeFileSync(p, JSON.stringify({ items: [{ id: "task-1", status: "done" }] }));
    expect(readBundleItems(p)).toHaveLength(1);
  });
});
```

## Acceptance criteria

- `resolveBlobPath("pangolin://ns/artifact/concerns/sha256:abc", "/root")` returns
  the path `/root/ns/artifact/concerns/sha256:abc.blob` (joined platform-natively),
  matching pangolin's documented layout
  `pangolin://<ns>/<type>/<name>/<hash>` → `<root>/<ns>/<type>/<name>/<hash>.blob`.
- `resolveBlobPath` returns `null` — not a throw and not a guessed path — for a
  ref with fewer or more than four path segments, including the dispatch-record
  form `pangolin://ns/dispatches/d-1`.
- `resolveBlobPath` returns `null` when any segment is `.` or `..`, so a crafted
  ref cannot escape `storageRoot`.
- `readBundleItems` returns the `items` array from a bundle JSON file, and
  returns `[]` when the file has no `items` key.
- `BundleItem` declares all five fields consumed downstream: `id`, `status`,
  `resultRef?`, `outputRefs?`, and `verify?: { passed?: boolean }`. The `verify`
  member is required here because `task-close` reads `item.verify.passed` to
  distinguish done-but-red from done-green; omitting it would force a cast at
  the consumer and put the shape outside the type system.
- `readBlob` returns `null` for an unresolvable ref and for a resolvable ref
  whose blob file does not exist; it never throws.

Test file: `src/core/pangolin-bundle.test.ts`.

## Task: add body field to CreateTaskInput

```yaml
id: task-tasks-body-field
depends_on: []
files:
  - src/core/tasks.ts
  - src/core/tasks.test.ts
status: done
review_mode: merged
model_hint: cheap
```

`createTask` currently overloads `description` — it becomes both the frontmatter
field and the entire page body. Passing a full four-section body would stuff the
whole thing into frontmatter. Add an optional `body` that takes precedence,
leaving existing callers unchanged.

## Implementation

```typescript
// src/core/tasks.ts — add to CreateTaskInput, and change the writePage body argument

export interface CreateTaskInput {
  title: string;
  wiki: string;
  description?: string;
  /** Full page body. When present it wins over `description` for the body only —
   *  `description` still populates the frontmatter field when supplied. */
  body?: string;
  segregation?: string[];
  blocking?: string[];
  channel?: string;
  required_pokemon_type?: string;
  estimate_minutes?: number;
}

// inside createTask, replace the writePage `body:` argument with:
//   body: input.body ?? input.description ?? [ ...existing default template... ].join("\n")
```

```typescript
// src/core/tasks.test.ts — append
import { readFileSync } from "node:fs";

it("uses body for the page body while description stays in frontmatter", () => {
  const r = createTask(vaultPath, {
    title: "Body precedence",
    wiki: "alpha",
    description: "short summary",
    body: "# Body precedence\n\n## Scope\nfull text\n",
  });
  const raw = readFileSync(r.path, "utf8");
  expect(raw).toContain("description: short summary");
  expect(raw).toContain("## Scope");
  expect(raw).not.toContain("description: '# Body precedence");
});
```

## Acceptance criteria

- `CreateTaskInput` gains an optional `body?: string`; all existing fields keep
  their current names and types.
- When `body` is supplied, the written page's body is exactly that string and
  the frontmatter `description` field still carries `description` when supplied.
- When `body` is omitted, behaviour is byte-identical to today: `description`
  becomes the body if present, otherwise the existing default four-section
  template is used.
- Every existing test in `src/core/tasks.test.ts` passes unchanged — the change
  is additive, so no existing call site is modified.

Test file: `src/core/tasks.test.ts`.

## Task: build follow-up plan json

```yaml
id: task-follow-up-plan
depends_on: [task-lock-path, task-four-section]
files:
  - src/core/follow-up-plan.ts
  - src/core/follow-up-plan.test.ts
status: done
```

Pure builder turning one ready stoa task into the two-item impl+verify plan.json
that lane B submits. Kept free of filesystem access so the emitted shape is
snapshot-testable without a vault.

## Implementation

```typescript
// src/core/follow-up-plan.ts
import { canonicalizeLockPath } from "./lock-path.js";
import { parseFourSection } from "./four-section.js";

export interface FollowUpPlanInput {
  taskId: string;
  body: string;
  segregation: string[];
  date: string; // yyyy-mm-dd, injected so the builder stays pure
}

/** The subset of pangolin's WorkItem this builder emits (Charter C4). */
export interface PlanItem {
  id: string;
  executor: string;
  inputs: Record<string, unknown>;
  depends_on: string[];
  resourceLocks: string[];
  needs?: Record<string, { from: string; select: { kind: "patch" } }>;
}

/** The subset of pangolin's Run this builder emits (Charter C4). */
export interface FollowUpPlan {
  id: string;
  queue: "followups";
  items: PlanItem[];
}

/** Build the lane-B plan.json object. Throws if a segregation entry is a glob or absolute. */
export function buildFollowUpPlan(input: FollowUpPlanInput): FollowUpPlan {
  const locks = input.segregation.map(canonicalizeLockPath);
  const scope = parseFourSection(input.body, "Scope");
  const outOfScope = parseFourSection(input.body, "Out of scope");
  const verification = parseFourSection(input.body, "Verification");

  return {
    id: `followup-${input.taskId}-${input.date}`,
    queue: "followups",
    items: [
      {
        id: "impl",
        executor: "dispatch",
        inputs: {
          subagent: "follow-up-implementer",
          workerInput: { instructions: `${scope}\n\nOut of scope:\n${outOfScope}` },
        },
        depends_on: [],
        resourceLocks: locks,
      },
      {
        id: "verify",
        executor: "dispatch",
        inputs: {
          subagent: "follow-up-verifier",
          workerInput: { instructions: verification },
          gate: {
            onRed: "spawn-fix",
            subject: "impl",
            maxFixAttempts: 1,
            fixTemplate: {
              executor: "dispatch",
              inputs: { subagent: "follow-up-fixer", workerInput: { instructions: verification } },
              resourceLocks: locks,
            },
          },
        },
        depends_on: [],
        resourceLocks: [],
        needs: { work: { from: "impl", select: { kind: "patch" } } },
      },
    ],
  };
}
```

```typescript
// src/core/follow-up-plan.test.ts
import { describe, it, expect } from "vitest";
import { buildFollowUpPlan } from "./follow-up-plan.js";

const body = "# T\n\n## Scope\ndo the thing\n\n## Out of scope\nnot that\n\n## Verification\nnpm test passes\n";

describe("buildFollowUpPlan", () => {
  const gateOf = (p: ReturnType<typeof buildFollowUpPlan>) =>
    p.items[1].inputs.gate as { maxFixAttempts: number; fixTemplate: { resourceLocks: string[] } };

  it("binds the verify item to impl's patch under the key `work`", () => {
    const plan = buildFollowUpPlan({ taskId: "task-x", body, segregation: ["./src/a.ts"], date: "2026-07-29" });
    expect(plan.items[1].needs?.work).toEqual({ from: "impl", select: { kind: "patch" } });
    expect(gateOf(plan).maxFixAttempts).toBe(1);
  });

  it("canonicalizes locks and gives impl and the fix template the same strings", () => {
    const plan = buildFollowUpPlan({ taskId: "task-x", body, segregation: ["./src/a.ts"], date: "2026-07-29" });
    expect(plan.items[0].resourceLocks).toEqual(["src/a.ts"]);
    expect(gateOf(plan).fixTemplate.resourceLocks).toEqual(plan.items[0].resourceLocks);
  });
});
```

## Acceptance criteria

- The emitted plan has `queue: "followups"` and exactly two items with ids
  `impl` and `verify`, in that order.
- The verify item's `needs` is exactly `{ work: { from: "impl", select: { kind: "patch" } } }`.
  The key must be the literal `work` per Charter §C3, because pangolin's
  `respawnLineage` hardcodes `fixNeeds.work` and a spawned fix would otherwise
  read a different path than the authored item.
- The verify item's `inputs.gate` is `{ onRed: "spawn-fix", subject: "impl",
  maxFixAttempts: 1, fixTemplate: {…} }` — `maxFixAttempts` is exactly `1` per
  Charter §I5 (retry bounded at one).
- `impl.resourceLocks` and `gate.fixTemplate.resourceLocks` are deep-equal, so
  the fix attempt contends on the same files as the original.
- Given `segregation: ["./src/a.ts"]`, both lock arrays are exactly `["src/a.ts"]`
  — canonicalized through `canonicalizeLockPath`, satisfying Charter §I1
  (byte-identical lock strings across lanes).
- Every item carries a non-empty `inputs.subagent` — `follow-up-implementer` on
  impl, `follow-up-verifier` on verify, `follow-up-fixer` on the fix template —
  per Charter §I3.
- A glob in `segregation` propagates the throw from `canonicalizeLockPath`
  rather than emitting a plan with an inert lock.
- The builder performs no filesystem or clock access: `date` is supplied by the
  caller.
- The return type is the declared `FollowUpPlan` interface — not
  `Record<string, unknown>` or `any` — with `PlanItem` covering `id`, `executor`,
  `inputs`, `depends_on`, `resourceLocks`, and optional `needs`. Tests index
  `plan.items[0]` without a cast, so a shape regression fails at compile time
  rather than at submit time.

Test file: `src/core/follow-up-plan.test.ts`.

## Task: task-import command

```yaml
id: task-cli-import
depends_on: [task-lock-path, task-four-section, task-pangolin-bundle, task-tasks-body-field]
files:
  - src/cli/commands/task-import.ts
status: done
```

Thin CLI wrapper harvesting implementer concerns out of a pangolin audit bundle
into the stoa backlog. Composes the three core modules; holds no logic of its
own beyond flag parsing and reporting, matching `task-list.ts`.

## Implementation

```typescript
// src/cli/commands/task-import.ts
import { Command } from "commander";
import { readBundleItems, readBlob } from "../../core/pangolin-bundle.js";
import { renderFourSection, validateEnvelope } from "../../core/four-section.js";
import { canonicalizeLockPath } from "../../core/lock-path.js";
import { checkTaskReadiness } from "../../core/task-readiness.js";
import { createTask, findTaskOnDisk } from "../../core/tasks.js";
import { resolveWiki } from "../../tools/_resolve-wiki.js";
import { getCtx } from "../_ctx.js";

export function registerTaskImport(p: Command) {
  p.command("task-import")
    .description("Harvest implementer concerns from a pangolin audit bundle into the task backlog")
    .requiredOption("--from-bundle <path>", "bundle.json from `pangolin orch audit --out`")
    .requiredOption("--storage-root <dir>", "pangolin local storage root")
    .option("--wiki <name>")
    .option("--json")
    .action(async (opts) => {
      const ctx = getCtx();
      const wiki = resolveWiki(opts.wiki, ctx.defaultWiki, ctx.vaultPath);
      const created: string[] = [];
      const skipped: { id: string; why: string }[] = [];

      for (const item of readBundleItems(opts.fromBundle)) {
        const ref = item.status === "done" ? item.outputRefs?.concerns : undefined;
        if (!ref) continue;
        const raw = readBlob(ref, opts.storageRoot);
        if (raw === null) { skipped.push({ id: item.id, why: "blob unreadable" }); continue; }

        let parsed: unknown;
        try { parsed = JSON.parse(raw); }
        catch { skipped.push({ id: item.id, why: "malformed JSON" }); continue; }

        const errs = validateEnvelope(parsed);
        if (errs.length) { skipped.push({ id: item.id, why: errs.join("; ") }); continue; }

        for (const c of (parsed as { concerns: any[] }).concerns) {
          try {
            const body = renderFourSection(c);
            const readiness = checkTaskReadiness(body);
            if (!readiness.ready) {
              skipped.push({ id: c.title, why: `not ready: ${readiness.missing.join(", ")}` });
              continue;
            }
            const id = `task-${c.title.toLowerCase().replace(/[^a-z0-9]+/g, "-").replace(/^-|-$/g, "")}`;
            if (findTaskOnDisk(ctx.vaultPath, id)) { skipped.push({ id, why: "already exists" }); continue; }
            const r = createTask(ctx.vaultPath, {
              title: c.title, wiki, body,
              segregation: (c.files ?? []).map(canonicalizeLockPath),
            });
            created.push(r.id);
          } catch (e) {
            skipped.push({ id: c.title ?? item.id, why: (e as Error).message });
          }
        }
      }

      if (opts.json) return console.log(JSON.stringify({ created, skipped }, null, 2));
      console.log(`created ${created.length}, skipped ${skipped.length}`);
      for (const s of skipped) console.log(`  skipped ${s.id}: ${s.why}`);
    });
}
```

```bash
# Verification — each must hold after the edit and fails before the file exists
test -f src/cli/commands/task-import.ts
grep -q 'registerTaskImport' src/cli/commands/task-import.ts
grep -q 'from "../../core/pangolin-bundle.js"' src/cli/commands/task-import.ts
grep -q 'checkTaskReadiness' src/cli/commands/task-import.ts
npx tsc --noEmit
```

## Acceptance criteria

- Exports `registerTaskImport(p: Command)`, matching the `registerX` convention
  used by `src/cli/commands/task-list.ts` and `task-create.ts`.
- Requires `--from-bundle <path>` and `--storage-root <dir>`; accepts optional
  `--wiki` and `--json`.
- Only items with `status === "done"` **and** a non-empty `outputRefs.concerns`
  are considered; all other items are ignored silently.
- A blob that is unreadable, is malformed JSON, or fails `validateEnvelope` adds
  one entry to `skipped` and processing continues to the next item — one bad
  blob never aborts the run and never throws out of the command.
- A concern whose rendered body fails `checkTaskReadiness` is skipped with the
  missing signal names included in the reason, and is never created. Per Charter
  §I2 there is no `--force` flag on this command.
- A concern whose derived id already exists on disk (per `findTaskOnDisk`) is
  skipped with reason `already exists`, so re-running on the same bundle creates
  no duplicates.
- `segregation` is written as the canonicalized `files` entries; a glob in
  `files` causes that single concern to be skipped with the thrown message, not
  the whole import.
- All logic lives in the imported core modules — this file contains no path
  string manipulation, no markdown rendering, and no blob path construction.

Test file: `src/core/four-section.test.ts` (behaviour is covered at the core-module
level; this wrapper is verified by the `tsc --noEmit` and grep checks above).

## Task: task-materialize command

```yaml
id: task-cli-materialize
depends_on: [task-follow-up-plan]
files:
  - src/cli/commands/task-materialize.ts
status: done
```

Thin CLI wrapper emitting one follow-up plan.json per ready pending task. One
run per follow-up, so a red verify in one cannot cascade into another.

## Implementation

```typescript
// src/cli/commands/task-materialize.ts
import { Command } from "commander";
import { writeFileSync, mkdirSync } from "node:fs";
import { join } from "node:path";
import { buildFollowUpPlan } from "../../core/follow-up-plan.js";
import { checkTaskReadiness } from "../../core/task-readiness.js";
import { listTasks } from "../../core/tasks.js";
import { readPage } from "../../core/pages.js";
import { getCtx } from "../_ctx.js";

export function registerTaskMaterialize(p: Command) {
  p.command("task-materialize")
    .description("Emit one follow-up plan.json per ready pending task")
    .requiredOption("--out-dir <dir>", "directory to write plan-<task-id>.json files into")
    .option("--wiki <name>")
    .option("--json")
    .action(async (opts) => {
      const ctx = getCtx();
      mkdirSync(opts.outDir, { recursive: true });
      const date = new Date().toISOString().slice(0, 10);
      const written: string[] = [];
      const skipped: { id: string; why: string }[] = [];

      for (const t of listTasks(ctx.vaultPath, { status: "pending", wiki: opts.wiki })) {
        const page = readPage(ctx.vaultPath, t.id, t.wiki);
        const readiness = checkTaskReadiness(page.body);
        if (!readiness.ready) { skipped.push({ id: t.id, why: `not ready: ${readiness.missing.join(", ")}` }); continue; }
        if (!t.segregation?.length) { skipped.push({ id: t.id, why: "no segregation paths" }); continue; }
        try {
          const plan = buildFollowUpPlan({ taskId: t.id, body: page.body, segregation: t.segregation, date });
          const out = join(opts.outDir, `plan-${t.id}.json`);
          writeFileSync(out, JSON.stringify(plan, null, 2));
          written.push(out);
        } catch (e) {
          skipped.push({ id: t.id, why: (e as Error).message });
        }
      }

      if (opts.json) return console.log(JSON.stringify({ written, skipped }, null, 2));
      console.log(`wrote ${written.length} plan(s), skipped ${skipped.length}`);
      for (const s of skipped) console.log(`  skipped ${s.id}: ${s.why}`);
    });
}
```

```bash
# Verification — each must hold after the edit and fails before the file exists
test -f src/cli/commands/task-materialize.ts
grep -q 'registerTaskMaterialize' src/cli/commands/task-materialize.ts
grep -q 'buildFollowUpPlan' src/cli/commands/task-materialize.ts
grep -F -q 'status: "pending"' src/cli/commands/task-materialize.ts
npx tsc --noEmit
```

## Acceptance criteria

- Exports `registerTaskMaterialize(p: Command)`; requires `--out-dir`, accepts
  optional `--wiki` and `--json`.
- Considers only tasks with `status: "pending"`.
- Writes exactly one file per emitted task, named `plan-<task-id>.json`, into
  `--out-dir`, creating that directory if absent. One run per follow-up — the
  command never merges two tasks into one plan file.
- A task failing `checkTaskReadiness` is skipped with the missing signal names
  in the reason and no file is written for it. Per Charter §I2 there is no
  `--force` flag.
- A task with empty or absent `segregation` is skipped with reason
  `no segregation paths`.
- A task whose `segregation` contains a glob or absolute path is skipped with
  the message thrown by `canonicalizeLockPath`; the remaining tasks still emit.
- Skipped tasks are left at `status: pending` and are not mutated in any way.
- All plan-shaping logic lives in `buildFollowUpPlan` — this file constructs no
  plan fields inline.

Test file: `src/core/follow-up-plan.test.ts` (plan shape is covered at the core-module
level; this wrapper is verified by the `tsc --noEmit` and grep checks above).

## Task: task-close command

```yaml
id: task-cli-close
depends_on: [task-pangolin-bundle]
files:
  - src/cli/commands/task-close.ts
status: done
```

Thin CLI wrapper writing a follow-up run's outcome back onto its stoa task. This
is what makes a failed follow-up land as durable history with the verifier's own
words rather than evaporating with the run.

## Implementation

```typescript
// src/cli/commands/task-close.ts
import { Command } from "commander";
import { readBundleItems, readBlob } from "../../core/pangolin-bundle.js";
import { updateTask } from "../../core/tasks.js";
import { readPage } from "../../core/pages.js";
import { resolveWiki } from "../../tools/_resolve-wiki.js";
import { getCtx } from "../_ctx.js";

/** `verify` -> 1, `verify~2` -> 2. Orders gate copies by circle-back attempt. */
function attemptOf(id: string): number {
  const m = /~(\d+)$/.exec(id);
  return m ? Number(m[1]) : 1;
}

export function registerTaskClose(p: Command) {
  p.command("task-close")
    .description("Write a follow-up run's outcome back onto its stoa task")
    .requiredOption("--from-bundle <path>", "bundle.json from `pangolin orch audit --out`")
    .requiredOption("--task-id <id>", "the stoa task this run was materialized from")
    .option("--storage-root <dir>", "pangolin local storage root (for verifier findings)")
    .option("--wiki <name>")
    .action(async (opts) => {
      const ctx = getCtx();
      const wiki = resolveWiki(opts.wiki, ctx.defaultWiki, ctx.vaultPath);
      const items = readBundleItems(opts.fromBundle);

      // Ids are `verify` and, after a circle-back, the gate copy `verify~N`.
      // The LAST attempt decides: an original red followed by a green copy is a success.
      const verifies = items
        .filter((i) => /^verify(~\d+)?$/.test(i.id))
        .sort((a, b) => attemptOf(a.id) - attemptOf(b.id));
      const last = verifies[verifies.length - 1];
      const green = last !== undefined && last.status === "done" && last.verify?.passed !== false;
      const status = green ? "completed" : "failed";

      let notes = `follow-up run outcome: ${status}`;
      if (opts.storageRoot) {
        const ref = last?.outputRefs?.findings;
        const findings = ref ? readBlob(ref, opts.storageRoot) : null;
        if (findings) notes += `\n\nVerifier findings:\n\n${findings}`;
      }

      const page = readPage(ctx.vaultPath, opts.taskId, wiki);
      const r = updateTask(ctx.vaultPath, {
        task_id: opts.taskId,
        wiki,
        expected_updated: page.frontmatter.updated,
        status,
        notes,
        agent_id: "pangolin-followup",
      });
      console.log(JSON.stringify(r, null, 2));
    });
}
```

```bash
# Verification — each must hold after the edit and fails before the file exists
test -f src/cli/commands/task-close.ts
grep -q 'registerTaskClose' src/cli/commands/task-close.ts
grep -q 'expected_updated' src/cli/commands/task-close.ts
grep -q 'readBundleItems' src/cli/commands/task-close.ts
npx tsc --noEmit
```

## Acceptance criteria

- Exports `registerTaskClose(p: Command)`; requires `--from-bundle` and
  `--task-id`, accepts optional `--storage-root` and `--wiki`.
- Identifies verify items by id matching `verify` or `verify~<N>`, so a gate copy
  spawned by a circle-back is included, and orders them by attempt number where
  `verify` is attempt 1 and `verify~N` is attempt N.
- **The last attempt decides.** Resolves `completed` only when the
  highest-attempt verify item has `status === "done"` and its
  `verify.passed !== false`; otherwise `failed`. A run where the original
  `verify` was red and the spawned `verify~2` is green therefore resolves
  `completed` — the circle-back succeeded, and marking it failed would
  contradict the run's own outcome.
- A run with zero verify items resolves `failed`, never `completed`.
- Reads the highest-attempt verify item's `outputRefs.findings` blob when
  `--storage-root` is supplied and appends it to `--notes` under a
  `Verifier findings:` heading; an absent or unreadable findings blob leaves the
  status decision unchanged.
- Reads `verify.passed` through the typed `BundleItem.verify` field — no `any`
  cast, so a shape change in the bundle reader surfaces at compile time.
- Passes `expected_updated` read from the task page immediately before the
  write, so the optimistic-concurrency check in `updateTask` is exercised rather
  than bypassed.
- Attributes the update to `pangolin-followup` via `agent_id`.
- Uses `readBundleItems` / `readBlob` for all bundle and blob access — this file
  constructs no blob paths and parses no bundle JSON inline.

Test file: `src/core/pangolin-bundle.test.ts` (bundle access is covered at the
core-module level; this wrapper is verified by the `tsc --noEmit` and grep checks above).

## Task: register the three commands

```yaml
id: task-cli-register
depends_on: [task-cli-import, task-cli-materialize, task-cli-close]
files:
  - src/cli/index.ts
status: done
is_wiring_task: true
review_mode: merged
model_hint: cheap
```

Wire the three new commands into the CLI root, following the existing
import-then-call pattern used for every other command in this file.

## Acceptance criteria

- `src/cli/index.ts` imports `registerTaskImport`, `registerTaskMaterialize`,
  and `registerTaskClose` from their respective
  `./commands/<name>.js` modules, matching the `.js`-extension convention every
  other import in the file uses.
- `buildProgram` (or the equivalent registration function already in the file)
  calls all three, placed adjacent to the existing `registerTaskCreate(program)`
  / `registerTaskList(program)` calls so task verbs stay grouped.
- `npx tsc --noEmit` exits 0.
- `node dist/bin.js --help` (after `npm run build`) lists all three of
  `task-import`, `task-materialize`, and `task-close`.
- No existing command registration is removed or reordered.

Test file: `src/cli/commands/task-update.test.ts` (existing CLI-level suite must
continue to pass; no new test file is added for pure registration).
