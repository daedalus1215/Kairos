# Dependency audit policy

## The gate

What we hold to: **production dependencies are vuln-free.** Run it, not the full audit:

```
cd backend  && npm audit --omit=dev
cd frontend && npm audit --omit=dev
```

(`npm run audit:prod` in each app does this.) A full `npm audit` includes dev tooling
(jest, eslint, vite, @nestjs/cli), and as of 2026-11-17 it cannot be green for any project
using that tooling, for the reason below.

## Current status (2026-11-17)

| Tree | Result |
|---|---|
| `frontend --omit=dev` | **0 vulnerabilities** |
| `backend --omit=dev` | 3 moderate — `typeorm@0.3.31`'s nested `glob` + `minimatch` |
| full audit (both) | red, all entries derived from the three root advisories below |

## Accepted exceptions

1. **picomatch ReDoS — GHSA-fc5q-39xc-vjpf (high, CVE-2026-112366), UNPATCHED.**
   "Picomatch through 4.0.7" — and 4.0.7 is the latest published, so *every* version is
   affected. It is a DoS-only advisory (CVSS 7.5, availability; attacker must supply a
   glob pattern like `+(*)`). Upstream shipped no fix as of 2026-11-17 (advisory still
   open, updated that day). Every modern toolchain depends on picomatch in some form —
   `vite 7 → tinyglobby`, `@nestjs/cli → @angular-devkit/core`, `jest/ts-eslint →
   micromatch` — so no version choice here removes it. It is **dev tooling only**:
   neither Dockerfile ships any of it (backend is `--omit=dev`, frontend is a static
   nginx image). **Re-run the audit after a patched picomatch lands; then a plain
   `npm audit` should go green.**

2. **glob AbortSignal bypass — GHSA-3g3m-2fjr-6pw4 (moderate) and minimatch globparts
   DoS — GHSA-g3hv-75wg-m249 (moderate), via `typeorm@0.3.31`.**
   Both are patched upstream (glob 14.0.6, minimatch 11.0.9), but typeorm's 0.3 line
   ended at 0.3.31 with no re-release, and its pinned majors (glob 10.x, minimatch 9.x)
   have no in-range patch. The only npm-proposed fix is `typeorm@1.1.3`, which (a) is a
   major ORM upgrade against a live Postgres schema and (b) pulls in `tinyglobby →
   picomatch 4.0.7` — i.e. it trades three moderate DoS advisories whose input is our
   own migration path patterns for the unpatched high from exception 1. Not worth it.
   Revisit when typeorm 1.x has been in production use for a while.

## Process

- `npm audit fix` (never `--force`) after any dependency change.
- A new **critical or high in production deps** blocks deploy until fixed or explicitly
  accepted here with a reason and a revisit date.
- Dev-tooling advisories: fixed when a patch exists in-range; otherwise documented here.
