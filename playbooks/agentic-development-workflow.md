# Agentic Development Workflow

> Status: proposed v0.1 · Updated: 2026-12-16 · Scope: reusable, repo-agnostic workflow
>
> This is a **playbook**, not an executable harness or a `SKILL.md`. It describes how to use a repository-local Mini Agent Harness; scripts, tests, and runtime evidence live in each target repository.

## Operating contract

- **Builder:** Cursor (existing subscription), working on a feature branch.
- **Reviewer:** Cursor in a separate review pass and fresh context. Review all changes; explicitly disclose that the reviewer is **not independent** from the builder's tool/provider.
- **Human:** Defines acceptance criteria, reviews residual risk, approves merge. No automatic merge to `main`.
- **Spend:** No additional subscriptions and no paid API calls. Local Python and repository commands perform deterministic checks.
- **Scope:** Full change review: correctness, security, tests, regression, maintainability, and documentation.
- **Boundary:** An LLM review is advice, not a verification gate. Automated gates decide pass/fail using exit codes and saved evidence.

## Lifecycle

```text
Task / acceptance criteria
  -> inspect repository + baseline
  -> feature branch / isolated worktree (optional)
  -> implementation + tests (Cursor builder)
  -> local deterministic gates (Python subprocess)
  -> Cursor reviewer (fresh pass; all changes)
  -> revise -> rerun gates as needed
  -> evidence + status summary
  -> draft PR (never auto-merge main)
  -> human decision
```

## Gates (minimum viable)

| Gate | Evidence / pass condition | Owner |
|---|---|---|
| G0 — Baseline | Repository and branch identified, clean/understood starting diff, acceptance criteria recorded | Harness + human |
| G1 — Scope | Only allowlisted files changed; no unauthorized deletes, secrets or artifacts committed | Deterministic script |
| G2 — Quality | Relevant formatter/linter/typecheck commands exit 0 when configured | Local process |
| G3 — Tests | Relevant test commands exit 0; record skipped/unavailable checks as **unchecked**, not PASS | Local process |
| G4 — Security | Secret scan and dependency/security commands (if configured) report no blockers; absent checks are **unchecked** | Local process |
| G5 — Review | Reviewer inspects full diff, cites file/line evidence and assigns severity; blocking findings fixed or explicitly escalated | Cursor + human |
| G6 — Release boundary | Draft PR points from feature branch to base branch; no merge or release action | GitHub + human |

**Fail closed:** A failing required gate blocks readiness. `unchecked`, `skipped`, `not_run`, and `PASS` are distinct states; do not silently turn missing tools into success. The reviewer cannot edit the gate implementation or its stored results in the same review step.

## Where Python intervenes

The Python CLI is the **orchestrator of commands, not an LLM reviewer**:

1. Read a minimal per-repo config listing commands, timeouts, allowlisted paths, and output directory.
2. Use `subprocess.run([...], shell=False, timeout=...)` to run configured quality and test commands.
3. Capture command, elapsed time, exit code, stdout/stderr paths, commit SHA, and UTC timestamp.
4. Produce machine-readable JSON status plus a short Markdown summary.
5. Return non-zero for any failed **required** gate. Never execute untrusted commands without owner review.

Example interface (illustrative; **not shipped in this repository**):

```bash
python3 tools/agent_harness.py check --config .agent-harness/config.json
python3 tools/agent_harness.py report --config .agent-harness/config.json
```

Do not assume these commands work until that repository has actually implemented and tested the CLI.

## Durable records versus temporary evidence

- **Reusable standards:** Keep this playbook and generic skill instructions in `ai-skills`.
- **Executable harness:** Maintain versioned implementation in its own appropriate source repository, if and when cross-repo extraction is justified. Until then, keep the working scripts in the target repo.
- **Repo configuration:** Keep its own `.agent-harness/config.json`, only after reviewing shell commands and path permissions.
- **Temporary logs and checkpoints:** `.agent-harness/runs/<run-id>/` in the target repo, ignored by Git. Never commit secrets or raw sensitive prompts.
- **Evidence to persist:** PR description or sanitized artifacts with test status, reviewer findings, and the exact commit checked.
- **Decision history:** Use an ADR only for consequential, durable architectural choices; Notion can link to the repository's canonical implementation.

## Recommended report shape

```json
{
  "schema_version": "0.1",
  "commit_sha": "<actual SHA>",
  "branch": "<actual feature branch>",
  "gates": {
    "scope": "pass",
    "lint": "unchecked",
    "tests": "unchecked",
    "security": "unchecked",
    "review": "unchecked"
  },
  "blocking_findings": [],
  "readiness": "blocked"
}
```

Set `readiness=ready_for_human_review` only if every configured required gate passes, reviewer findings are resolved, and a draft PR exists. That is **not** release approval.

## Cursor review prompt

```text
You are reviewing a feature-branch diff as a separate pass.
Inspect the entire diff against the acceptance criteria and repository conventions.
Identify correctness, security, test, regression, and maintainability issues.
For each finding, give severity, file/line, concrete consequence, and fix suggestion.
Do not claim any tests ran unless you can cite the recorded command and exit code.
Do not modify gates, test results, or the protected main branch.
Return BLOCK / CHANGES_REQUESTED / NO_BLOCKERS_FOUND and list unchecked items.
```

## Adoption checklist

1. Define one small task with explicit acceptance criteria.
2. Create a feature branch; identify protected paths.
3. Run the current test suite manually to establish a baseline.
4. Implement only the checks that can actually run in this repository.
5. Run Cursor's separate review pass on the full diff.
6. Fix problems and rerun affected gates.
7. Create a **draft PR**, attach truthful evidence, and leave merging to a human.

## Next improvements (only after measured need)

- Add a reusable template for per-repo config and JSON Schema.
- Add integration tests for gate failures, timeouts, missing commands, and dirty trees.
- Add a GitHub Actions required check when local checks are stable.
- Introduce worktree isolation and multiple worker agents only when a single-worker workflow is demonstrably a bottleneck.

## Related skills

- [AI Agent Builder](../execution/ai-agent-builder/SKILL.md)
- [Engineering Principles](../foundation/engineering-principles/SKILL.md)

This workflow deliberately avoids depending on any paid LLM API or a particular backend stack.
