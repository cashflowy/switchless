# Cleanup CI/deploy workflows

## Status: NOT STARTED

Standardize CI/deploy workflows to match the reference implementation
in `statements.finopsbricks.com` (completed 2026-12-05).

## Checklist

- [ ] Bump GitHub Actions to latest versions:
  - `actions/checkout@v3` -> `@v4`
  - `actions/setup-node@v3` -> `@v4`
  - `dorny/paths-filter@v2` -> `@v3`
  - `actions/cache@v3` -> `@v4`
  - Note: `dorny/test-reporter@v1` stays (no v2 exists)
  - These are Node 16->20 internal runtime bumps, no breaking changes

- [ ] Remove dead `patch-package` global install from deploy.yml
  - Verify no `patches/` directory exists and patch-package not in package.json
  - If patches exist, do NOT remove — skip this fix

## Reference

See `statements.finopsbricks.com` commit `3ebe35a1` for the reference implementation.

## Done when

All checked items above are applied, committed, pushed, and CI passes.
