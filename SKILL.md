---
name: review
description: Review, improve, and verify a repository's uncommitted changes. Use for a cleanup and correctness pass before handing off or committing work.
license: Apache-2.0
---

# Review Skill

Review and apply changes by default. Return findings when asked for a review only, and honor a narrower scope when specified.

## Scope and parallel review

1. Read the repository instructions and establish the review target. Default to all uncommitted changes, including staged and unstaged diffs and relevant untracked files. Honor any specified path or comparison range and preserve unrelated work.
2. For substantial changes, delegate independent risk areas or simplification passes when subagents are available. Give reviewers the same scope and ask them for findings and evidence. Lead the initial review directly for small diffs or when subagents are unavailable.

## Correctness

1. Follow changed code through its normal entry points. Base the review on the risks in the diff. Trace interface changes to existing callers, data changes to older records, and state transitions through failure, retries, and concurrency as relevant.
2. For each candidate, record where it occurs, what triggers it, and what breaks. Trace the actual code path or run a focused reproduction to confirm that the change introduces or exposes the issue. For consequential findings, have someone other than the finder recheck the evidence when possible.
3. Merge findings with the same root cause and rank them by impact. Apply confirmed fixes within scope when making changes. Report material open questions separately.

## Simplify

Review the changes from four angles. Split these passes among subagents when running in parallel.

- **Reuse.** Look for existing helpers and patterns before adding code. Reuse them when their contracts match. Consolidate repeated logic when it makes the callers clearer.
- **Simplicity.** Remove dead code, redundant state, and needless forwarding wrappers. Shorten branches and make the data flow easy to follow. Keep checks that enforce real invariants and prune redundant guards, hashes, or snapshots.
- **Efficiency.** Look for repeated reads, calculations, or allocations and updates that do no work. Fix concrete waste in the changed paths, especially code that runs often.
- **Abstraction.** Put each responsibility in the component that owns it. Keep dependencies explicit, reduce shared mutable state, and expose only what callers need.

The main agent reconciles overlapping or conflicting suggestions and applies the smallest useful improvements. Preserve behavior and interfaces during refactors. Give any agents making edits disjoint files.

## Finish the change

- **Tests.** Merge tests that exercise the same behavior and preserve coverage for distinct cases. Add a regression test when existing tests miss a confirmed risk.
- **Documentation.** Align affected docs with the final code. Rewrite sections that have become hard to follow. Use short sections, steps, and examples that help readers act.
- **Files.** Remove stale drafts and generated artifacts in scope after confirming they are disposable. Flag files with unclear ownership and check tracked and untracked files against the project's ignore rules.
- **Project memory.** Condense notes in the project's established memory location. Keep durable decisions, user preferences, and verified operational details. Prune superseded facts and one-off logs.

## Verify and report

- Review the final diff and Git status. Run the smallest checks that cover the changed behavior, docs, or packaging. Expand verification if the changes cross shared interfaces.
- State the scope and lead with the most consequential findings. Give their locations and distinguish applied fixes from remaining issues. Summarize the checks run and any material gaps. Stage, commit, or push only when requested.
