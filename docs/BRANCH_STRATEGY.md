# Branch Strategy

## Branches
- `dev` — active development, force-push allowed, WIP builds
- `qa` — validation branch, no force-push; PRs from dev → qa for testing
- `prod` — release-ready tags only; PRs from qa → prod for signed releases

## Flow
```
dev (force-push OK) → PR → qa (no force-push) → PR → prod (tags only)
```

## Protection Rules (configure in GitHub)
- `qa`: require PR review, status checks (build, verification), no force-push
- `prod`: require PR review, status checks, no force-push, restrict pushes to tags only (`refs/tags/*`)

## Tagging
- Release tags on `prod`: `v<date>-<build_number>` e.g., `v20261219-001`
- Pre-release/rc tags: `v<date>-<build_number>-rc1`

## Note on `plan/initial-hardening`
- Kept for history; new work starts from `dev`
- `dev` initially created from `plan/initial-hardening`