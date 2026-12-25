---
name: verify
description: Model-agnostic verification of AI-generated changes and task outcomes using acceptance criteria, deterministic checks, end-to-end evidence and explicit PASS/FAIL/BLOCKED reporting. Use after implementation, before claiming completion, before PR readiness or when investigating regressions. Works with Claude Code, Cursor, Codex, Gemini CLI and other coding agents when their environment provides execution tools.
---

# Verify — Evidence-Based Completion

Use the project's own test tools and source of truth. This skill is a **procedure**, not an executable test harness or permission boundary. Never treat the presence of this file as proof that any check ran.

## Inputs

- Task scope and measurable acceptance criteria, including negative cases.
- Repository and current branch/commit; starting diff; protected paths.
- Available commands, sandbox, service runtime, test data and external access.
- Risk classification, approval constraints and retry/time budget.

If criteria or tools are missing, state the uncertainty and ask for essential constraints when needed. Do not infer a pass condition from a plausible-looking implementation.

## Verification procedure

1. **Establish baseline.** Inspect scope, starting git diff and configured checks; note any pre-existing failures. Do not overwrite unrelated user edits.
2. **Map criteria to checks.** Prefer existing unit/integration/E2E tests and acceptance tests. Add targeted tests only within approved scope. Choose real behavior tests where feasible (browser/API/container), not merely a file review.
3. **Run deterministic checks first.** Lint/typecheck, relevant tests, security/scope checks and build as configured. Capture exact commands, exit codes, timestamps, commit SHA and sanitized evidence references.
4. **Exercise the outcome end-to-end.** Start an isolated environment or use a permitted test target; cover success, failure and edge cases. For UI, inspect rendered behavior; for API, verify response and side effects; for RAG/agents, use versioned evaluation datasets and traces.
5. **Analyze and repair failures.** Distinguish pre-existing issues from regressions. Fix only within authorized scope, then rerun affected checks and verify no regression. Respect a bounded retry budget; escalate after exhaustion.
6. **Review integrity.** Check that tests, fixtures, thresholds, policies, gate scripts or result artifacts were not weakened to obtain a pass. Protect gate changes using external CI/review controls where available.
7. **Report truthfully.** Provide acceptance-criteria status, evidence, unchecked items, blockers, risks and verdict. A model's confidence or a reviewer agent's opinion is not a deterministic pass.

## Status semantics

- **PASS:** All mandatory checks ran successfully for the exact assessed revision; acceptance criteria have evidence.
- **FAIL:** One or more required checks or criteria failed.
- **BLOCKED:** Required checks could not run, trusted environment/evidence is missing, or required approvals are absent.
- Track optional checks as `PASS`, `FAIL`, `SKIPPED` or `UNCHECKED` individually. Never silently convert SKIPPED/UNCHECKED to PASS.
- A verification verdict is **not** approval to deploy, merge or release.

## Hard boundaries

- Do not change, disable, weaken or bypass tests, security checks or baselines just to produce green results.
- No fabricating commands, test outcomes, screenshots, tool access or test coverage.
- Do not execute untrusted commands, leak credentials, access production or delete data without authorization.
- Keep execution isolated, least-privileged, scoped and time-bounded. Use deterministic permission enforcement outside prompts.
- Never push to protected branches, merge, deploy production, change secrets or perform irreversible operations without the required human approval.
- Reviewers should work in a separate pass; LLM review is advisory and not equivalent to independently protected CI.

## Evidence report

```markdown
## Verification report
- Task / acceptance criteria:
- Repository / branch / commit:
- Scope examined:
- Commands executed (exact command, exit code, evidence path):
- E2E scenarios exercised and observed results:
- Required gate statuses: PASS / FAIL / BLOCKED
- Optional checks: PASS / FAIL / SKIPPED / UNCHECKED
- Pre-existing failures / unresolved risks:
- Retry attempts and changes:
- Final verdict: PASS / FAIL / BLOCKED
- Human approvals still needed:
```

Prefer a small, reproducible and sanitized artifact attached to a draft PR. Never commit raw sensitive logs or temporary worktrees.

## Domain-specific checks

| Domain | Check examples |
| --- | --- |
| UI | Playwright flows, responsive screenshots, console errors, accessibility smoke tests |
| Backend | Validation/auth, API contracts, integration tests, failed dependencies |
| Database | Disposable migrations, constraints, transaction behavior, query plans |
| RAG | Versioned golden set, retrieval recall, groundedness, latency and cost |
| Tool-using agents | Task outcome, tool boundaries, retries, traces and recovery |
| Automation | Idempotency, side effects, retries and failure alerts |
| Research | Citation validity, conflicting sources, date and confidence |

For the complete branch-to-PR process, use [Agentic Development Workflow](../../playbooks/agentic-development-workflow.md). Executable scripts and project-specific commands belong in the target repository.