---
name: review
description: Review, improve, and verify a repository's uncommitted changes. Use for a cleanup and correctness pass before handing off or committing work.
license: Apache-2.0
---

# Review Skill

Review and apply changes by default. Return findings when asked for a review only, and honor a narrower scope when specified.

## Scope and parallel review

1. Check repository instructions, Git status, and staged and unstaged diffs. Inspect relevant untracked files. Use the full uncommitted change set by default and preserve unrelated work.
2. For substantial changes, assign independent passes to subagents when available. Give reviewers the same change set so they can assess it from their assigned angle. Ask for the location, impact, and smallest useful fix. Review directly when the diff is small or subagents are unavailable.

## Correctness

Follow changed code through its normal entry points. Check contracts and failure paths, and fix confirmed bugs and regressions within scope.

## Simplify

Review the changes from four angles. Split these passes among subagents when running in parallel.

- **Reuse.** Look for existing helpers and patterns before adding code. Reuse them when their contracts match. Consolidate repeated logic when it makes the callers clearer.
- **Simplicity.** Remove dead code, redundant state, and needless forwarding wrappers. Shorten branches and make the data flow easy to follow. Keep checks that enforce real invariants and prune redundant guards, hashes, or snapshots.
- **Efficiency.** Look for repeated reads, calculations, or allocations and updates that do no work. Fix concrete waste in the changed paths, especially code that runs often.
- **Abstraction.** Put each responsibility in the component that owns it. Keep dependencies explicit, reduce shared mutable state, and expose only what callers need.

The main agent checks the findings against the code, resolves conflicts, and applies the smallest useful improvements. Preserve behavior and interfaces during refactors. Give any agents making edits disjoint files.

## Finish the change

- **Tests.** Merge tests that exercise the same behavior and preserve coverage for distinct cases. Add a regression test when existing tests miss a confirmed risk.
- **Documentation.** Align affected docs with the final code. Rewrite sections that have become hard to follow. Use short sections, steps, and examples that help readers act.
- **Files.** Remove stale drafts and generated artifacts in scope after confirming they are disposable. Flag files with unclear ownership and check tracked and untracked files against the project's ignore rules.
- **Project memory.** Condense notes in the project's established memory location. Keep durable decisions, user preferences, and verified operational details. Prune superseded facts and one-off logs.

## Verify and report

- Review the final diff and Git status. Run the smallest checks that cover the changed behavior, docs, or packaging. Expand verification if the changes cross shared interfaces.
- Summarize applied fixes, validation, and any remaining concrete issue. Stage, commit, or push only when requested.
