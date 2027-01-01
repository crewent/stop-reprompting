---
name: stop-reprompting
description: >-
  Apply a bounded implementation checklist when the user explicitly asks to
  stop re-prompting or to deliver a scoped coding change in one pass. Use only
  on direct user invocation; do not auto-apply.
disable-model-invocation: true
---

# Stop re-prompting (bounded change)

Use this when the user wants one focused implementation pass—not a long back-and-forth of “should I…?”.

## Checklist

1. **Acceptance checks** — Turn the request into 2–5 verifiable checks (behavior, files, tests, or docs named in the ask). If something is ambiguous and blocks a check, ask one tight question; otherwise proceed.
2. **Scope and permissions** — Edit only what the user allowed (paths, no commit/push/deploy unless asked). Do not expand scope with drive-by refactors.
3. **Preserve prior constraints** — Honor limits from earlier messages in the thread (forbidden files, “no network”, style rules). Interruptions do not reset those rules.
4. **Implement** — Smallest correct diff that satisfies the checks.
5. **Verify** — Run the checks you can (tests, linters, static reads). Only claim success for checks you actually observed.
6. **Close gaps in scope** — If verification fails, fix within the same bounds; do not ask to retry unless blocked.
7. **Report** — Few lines: what changed, checks run and their output, what was not verified. If the user asked for only a brief answer, give only that.

Never invent test results, URLs, or repo state.

## Example (not HTML)

**User:** “Cap `ListOrders` at 100 items. Return gRPC `InvalidArgument` when exceeded. Add one table test. Do not change billing. No commit.”

**Checks:** (1) >100 items → `InvalidArgument`, (2) ≤100 unchanged, (3) new table test exists and passes, (4) billing packages untouched.

**Do:** implement handler + test, run targeted `go test`, report package paths and trimmed output.

**Brief mode:** If they only wanted the error string name, answer in one line after naming the check you used.