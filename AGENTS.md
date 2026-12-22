# AGENTS.md

## Purpose

This file gives repo-specific instructions to automated coding agents working in this project.

## Dependency Maintenance Policy

- Do not solve routine dependency maintenance or audit findings with `pnpm.overrides`, `resolutions`, or lockfile-only transitive pinning.
- Prefer upgrading the direct package that owns the vulnerable dependency path.
- Treat overrides as a last-resort temporary containment measure only when there is no viable upstream/direct-package fix. If that ever happens, call it out explicitly and explain why.
- Do not hide audit issues by muting, ignoring, or suppressing them unless the user explicitly asks for that and understands the tradeoff.
- After changing dependency versions, update the lockfile through the package manager rather than editing it manually.

## Audit Fix Workflow

- Start by identifying the exact vulnerable path from the audit output.
- Trace the vulnerable package back to the direct dependency that introduced it.
- Upgrade the smallest sensible direct package set that removes the vulnerable path.
- Prefer ecosystem-aligned upgrades over clever one-off fixes.
- If a major-version upgrade is needed, verify the app still builds and note any follow-up work clearly.

## Verification Requirements

- After dependency changes, rerun the audit and confirm the vulnerability count is actually zero or otherwise improved as expected.
- Run the relevant build(s) after dependency changes.
- Run the relevant lint/test command when the changed toolchain affects linting, bundling, transpilation, or test execution.
- If verification fails because the newer toolchain exposes pre-existing issues, report that separately from the audit fix. Do not blur the two together.

## Frontend Tooling Notes

- This repo's frontend ESLint config imports packages directly in `frontend/eslint.config.js`. If that config imports a package, make sure it is declared in `frontend/package.json`.
- When upgrading Vite, also check its `esbuild` peer/dependency expectations and align the installed version if needed.
- Toolchain upgrades can surface stricter React and TypeScript lint rules. Treat those as follow-up code quality issues unless they directly block the requested security fix.

## Build and Runtime Notes

- Railway builds the Web UI with Railpack. Node comes from `.nvmrc`, pnpm from `packageManager`, and the install is `pnpm install --frozen-lockfile`, so commit the lockfile that matches `package.json`. There is no `nixpacks.toml` any more; Railpack never read it.
- pnpm 11+ reads only auth/registry settings from `.npmrc`. All other settings live in `pnpm-workspace.yaml` (camelCase), and dependency build scripts run only if listed under `allowBuilds` (prisma, @prisma/engines, esbuild). pnpm 12 stops on unknown keys there.
- pnpm 11+ rejects package versions published less than 24 hours ago (`minimumReleaseAge`). Railway's `pnpm install --frozen-lockfile` enforces this, while a local install against a warm store may not. When pnpm appends `minimumReleaseAgeExclude` entries to `pnpm-workspace.yaml`, do not commit them. Lower those ranges to the newest version older than a day, delete `pnpm-lock.yaml`, and run `pnpm install` again, so the policy itself picks the versions.
- The ZAP service is built from `ZAP/Dockerfile` (`zaproxy/zap-stable:latest`), and the backend always reaches it on port 8080 of `ZAP_API_URL`.
- The schema is applied at build time by `backend/scripts/post-build.ts` with `prisma db push --accept-data-loss`, only when `DATABASE_URL` is set during the build. Prisma 7 refuses that command when an AI agent runs it, until the user consents. For local tests, create the schema by building the previous version, or ask first.
- Never log `DATABASE_URL`: it contains the database password.

## Known Prisma 5 to 7 / Mantine 7 to 9 notes (December 2026)

- Prisma 7: `url` is no longer allowed in `schema.prisma`; it comes from `backend/prisma.config.ts`. That config uses `process.env.DATABASE_URL ?? ''` instead of `env()`, so the app still builds without a database. The client is generated into `backend/src/generated/prisma` (git-ignored) as CommonJS with `importFileExtension = ""`, so plain `tsc` can compile it. `PrismaClient` needs the `@prisma/adapter-pg` adapter.
- Pin `prisma`, `@prisma/client` and `@prisma/adapter-pg` to the same exact version. The npm `latest` tag of `prisma` pointed at an 8.0 release candidate.
- A database created by Prisma 5 with this schema needs no changes under Prisma 7 (`db push` reports it in sync), and existing rows read back unchanged.
- TypeScript 7 has no JS API, so typescript-eslint cannot use it. The frontend installs `@typescript/native` (TS 7, gives `tsc`) and aliases `typescript` to `@typescript/typescript6` for ESLint. The backend uses TS 7 directly, with `module`/`moduleResolution` `nodenext` and `types: ["node"]`.
- The frontend `build` runs `tsc -b`. Plain `tsc` checked nothing, because `frontend/tsconfig.json` only holds project references.
- Mantine 9: `Collapse` takes `expanded`, not `in`; `Text` has no `color` prop, so use `c`; `DateTimePicker.onChange` passes a local `'YYYY-MM-DD HH:mm:ss'` string, which is parsed with `dayjs`; `defaultRadius: 'sm'` keeps the pre-v9 look.
- `pnpm audit` still lists `mysql2` and `effect`, which `prisma` 7.10.1 pins exactly in its CLI. They clear when Prisma ships a release that updates them; no override.

## Change Hygiene

- Keep fixes targeted. Do not mix unrelated refactors into dependency maintenance work.
- Explain which direct packages were upgraded and why.
- If a change introduces new warnings or exposes old lint errors, say so plainly.
- Do not leave temporary policy workarounds behind without documenting them.
