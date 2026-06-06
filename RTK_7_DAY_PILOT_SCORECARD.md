# RTK 7-Day Pilot Scorecard

Date started: TBD
Owner: Anthony
Status: Ready for pilot

## Goal

Measure whether RTK materially reduces Codex token burn without hiding useful diagnostics, slowing builds, or adding operational risk.

## Pilot Rules

- Use explicit RTK wrappers only.
- Do not enable global hooks.
- Do not run RTK around external mutation commands.
- Do not run production-adjacent commands without Anthony approving the exact command list.
- If RTK output is too compact to make a safe decision, rerun the raw command.

## Repos And Workflows

| Day | Repo/workflow | Command | Raw exit | RTK exit | Raw bytes | RTK bytes | Savings | Diagnostics preserved | Risk class | Decision |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| 1 | RTK / Rust | `cargo test` vs `rtk cargo test` | TBD | TBD | TBD | TBD | TBD | TBD | Low | TBD |
| 2 | JS/TS app | `npm test` vs `rtk npm test` | TBD | TBD | TBD | TBD | TBD | TBD | Low | TBD |
| 3 | JSON/API inspection | raw JSON vs `rtk json --keys-only` | TBD | TBD | TBD | TBD | TBD | TBD | Low/read-only | TBD |
| 4 | Build logs | raw build log vs `rtk log` | TBD | TBD | TBD | TBD | TBD | TBD | Low | TBD |
| 5 | Large diffs | `git diff` vs `rtk git diff` | TBD | TBD | TBD | TBD | TBD | TBD | Low | TBD |
| 6 | Internal tooling | TBD | TBD | TBD | TBD | TBD | TBD | TBD | Medium | TBD |
| 7 | Production-adjacent read-only | Requires exact approval | TBD | TBD | TBD | TBD | TBD | TBD | High | TBD |

## Decision Criteria

Use RTK by default for a command class only when:

- Exit codes match.
- Savings are material.
- Important diagnostics are preserved.
- The command is local/read-only or explicitly approved.
- The RTK wrapper does not slow the workflow meaningfully.

Consider project-local hooks only when:

- The repo shows repeated material savings.
- Hook behavior is measured in that repo.
- Exit codes remain correct.
- Diagnostics remain sufficient.
- A rollback/uninstall command is documented.

## Command Classes

| Command class | Starting policy | Promote if |
| --- | --- | --- |
| Large JSON/API output | Use RTK explicitly | `rtk json` saves >50% and preserves required fields. |
| Noisy build/test logs | Use RTK explicitly | RTK preserves failure details and exit codes. |
| Compact git/status commands | Use raw first | Only promote for large diffs or logs. |
| JS/TS npm scripts | Measure first | Promote only if output is genuinely noisy. |
| Production-adjacent workflows | Approval required | Promote only after exact read-only pilot approval. |

## Weekly Readout

At the end of the pilot, summarize:

- Total raw bytes.
- Total RTK bytes.
- Approximate token savings.
- Commands where RTK should become default.
- Commands where raw output should remain default.
- Any missed diagnostics.
- Any workflow slowdown.
- Hook candidates, if any.
- Repos that should get `AGENTS.md` RTK guidance.

## Final Decision

| Decision | Status |
| --- | --- |
| Explicit wrappers globally | TBD |
| Project-local hooks in low-risk repos | TBD |
| Global hooks | No by default |
| Production-adjacent usage | Approval-gated |
