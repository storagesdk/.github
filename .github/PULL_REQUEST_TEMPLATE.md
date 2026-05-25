<!--
Title: use a conventional commits format, e.g.
  feat(s3): support POST policies on uploadUrl
  fix(tigris): map duplicate fork to Conflict
  chore: rename TIGRIS_BUCKET → STORAGESDK_BUCKET in examples

Types: feat, fix, chore, docs, refactor, test, build, ci, perf, style, revert.
Subject: imperative mood, lowercase, no trailing period.
-->

## Summary

<!-- 1-3 bullets on what this changes and why. The "why" matters more than the "what" — the diff shows the "what". -->

## Test plan

<!-- How you verified the change. Reviewers should be able to reproduce. -->

- [ ] `pnpm check && pnpm typecheck && pnpm build && pnpm test`
- [ ] Manual check, if relevant: <!-- e.g. ran example X against MinIO -->

## Notes for reviewers

<!-- Optional: anything specific you want eyes on, known limitations, follow-ups, etc. Delete this section if there's nothing to add. -->
