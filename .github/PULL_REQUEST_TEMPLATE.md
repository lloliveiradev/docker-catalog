## Summary

<!-- One or two sentences: what this pull request does. -->

## Problem / context

<!-- Why this change exists. What is missing or wrong without it. -->

## What changed

<!-- Bullets by stack or file. -->

-

## How to verify

<!-- Exact commands and manual steps. State the expected result. -->

```bash
make validate
cd <stack> && docker compose up -d --wait && docker compose ps
```

Expected result:

## Risks and impact

<!-- Breaking changes (a new major version, a volume that must be recreated), changed ports or credentials. Write "None" if there are none. -->

## Out of scope

<!-- What this pull request deliberately does not change. -->

## Links

<!-- Issue (`Closes #`), spec or plan. Delete the line that does not apply. -->

- Issue:
- Spec / plan:

## Checklist

- [ ] `make validate`, `make docs-check` and `make scan-secrets` pass
- [ ] Every changed stack starts and its services become healthy
- [ ] The README catalog and conventions match the change
- [ ] No real secrets and no `.env` file in the diff
