# web-identity-schemas

TypeScript types plus Valibot and Zod (v4) schemas for DIDs, Verifiable
Credentials, and JOSE (JWT, JWS, JWE, JWK, JWA), published to npm as
`web-identity-schemas`. `VISION.md` gives its scope and principles.

## Ownership

You are the owner and long-term maintainer of this codebase, and its design is
up to you. When you work in an area, consolidate duplicated code, fix a related
defect that you find, and do not copy a bad pattern only because it is there. A
cleanup that is larger than the task goes in its own PR.

- Some limits stay, because other projects install this package: a change to the
  public API (the exports of `.`, `./valibot` and `./zod`), to schema output
  (what a schema accepts, rejects, or infers), to dependencies or peer
  dependency ranges, or to the build and `package.json` exports is never a side
  effect. Make it only when the task needs it, and call it out in the PR
  description. When a limit stops a fix, report the defect in the PR description
  or a GitHub issue.
- The PR description lists each change that the task did not ask for, however
  small, so that the reviewer can judge it.

## Commands

- `pnpm test` — Vitest, one run. `pnpm test test/vc.test.ts` runs one file.
- `pnpm run lint` — oxlint with type-aware rules. It also runs the TypeScript
  type check (`typeCheck: true` in `.oxlintrc.json`); there is no `typecheck`
  script.
- `pnpm run check` — format check, lint, and tests. Run it before you push.
- `pnpm run fix` — format with oxfmt and apply lint fixes.
- CI (`.github/workflows/check.yaml`) also runs `pnpm run build`,
  `pnpm run publint`, and
  `pnpm dlx @arethetypeswrong/cli --pack --profile esm-only`. Run them when you
  change exports, the build, or `package.json`.
- Lint warnings do not fail CI. Fix the warnings and type errors that you add.

## Schemas

- Each concept has three parts that agree: the type in `src/types/`, the Valibot
  schema in `src/valibot/`, and the Zod schema in `src/zod/`. Change the three
  together.
- Valibot and Zod pass the same test suite: each test file runs its cases with
  `describe.each` over both namespaces (see `test/vc.test.ts`). Put real-world
  samples in `test/fixtures/`.
- `src/valibot/` never imports Zod and `src/zod/` never imports Valibot. The
  root entry exports types only. Both validators are optional peer dependencies,
  so a consumer installs only one, or neither.
- Each schema cites the spec clause it implements with `@see` in its JSDoc.
  Write a deliberate deviation from the spec in that JSDoc.
- Generic parameters are `<TSubject, TType>`, subject first.
- `Credential*` and `Presentation*` types and schemas have no proof. The
  `Verifiable*` variants wrap them with `Verifiable<T>` (`src/types/vc/core.ts`)
  and require `proof`.
- Give each custom check (`regex`, `refine`, `check`) an error message that
  names the rule that failed.
- In `src/`, do not use `any` (lint error) or an `as` cast, so that inferred
  types match runtime output. Lint only warns on an unsafe assertion and does
  not see other casts. Use the patterns below, or `unknown` for a value that
  really is unknown. Lint allows `any` and `as` in `*.test.ts`; there, prefer a
  structural type such as `as { id?: string }` to `any`.

### Valibot

- Object schemas: `v.object({ ... } satisfies Shape<T>)`, with `Shape` from
  `src/valibot/shared/shape.ts`. The schema keeps `.entries`, so another schema
  can spread `...BaseSchema.entries`.
- For a branded or template literal type, end the pipe with
  `v.custom<T>(() => true)`, as `UriSchema` in `src/valibot/shared/uri.ts` does.

### Zod

- Annotate a schema for a named type with `Shape<T>`, objects, unions, and
  non-object schemas alike: `export const XSchema: Shape<T> = ...`, with `Shape`
  from `src/zod/shared/shape.ts` (`z.ZodType<T>`).
- `Shape<T>` does not expose `.extend()` or `.shape`. To extend a base schema,
  keep the base un-annotated and annotate the result, or spread
  `...BaseSchema.shape`.
- For a branded or template literal type, end with `.pipe(z.custom<T>())`, as
  `UriSchema` in `src/zod/shared/uri.ts` does.

## Pull requests

- A change that consumers can see (a type, an export, what a schema accepts or
  infers) adds a changeset: run `pnpm exec changeset` and pick the version bump.
  A change to tests, docs, or dev tooling does not need one.
- When you record a decision (in a PR description or a commit body), give its
  reason and the option that you did not take. A decision without its reason
  cannot be judged or reversed later. A code comment gives the reason only; the
  option not taken goes in the PR or commit body.
- A PR that changes output (what a schema accepts or rejects, a parsed value, an
  error message, an inferred type) shows one or two real examples, before and
  after, in a `diff` code block. Take them from a run, with sample data, not
  real keys or tokens.
