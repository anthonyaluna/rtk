# RTK 7-Day Pilot Scorecard

Date started: 2026-06-27
Owner: Anthony
Status: One-day local scorecard run complete; cross-repo 7-day pilot still open

## Goal

Measure whether RTK materially reduces Codex token burn without hiding useful diagnostics, slowing builds, or adding operational risk.

## Pilot Rules

- Use explicit RTK wrappers only.
- Do not enable global hooks.
- Do not run RTK around external mutation commands.
- Do not run production-adjacent commands without Anthony approving the exact command list.
- If RTK output is too compact to make a safe decision, rerun the raw command.

## Environment

- Branch tested: `codex/rtk-security-token-savings`.
- Upstream base: `rtk-ai/rtk:develop` at `d3553fb`.
- Local RTK binary: `target\gnu-scorecard\debug\rtk.exe`.
- RTK version tested: `0.42.4`.
- Windows default MSVC build failed because `link.exe` was unavailable.
- GNU Rust toolchain succeeded: `stable-x86_64-pc-windows-gnu`.
- Measurement artifacts are ignored under `target\scorecard-outputs`.

## Measured Runs

| # | Repo/workflow | Command | Raw exit | RTK exit | Raw bytes | RTK bytes | Savings | Diagnostics preserved | Risk class | Decision |
| --- | --- | --- | ---: | ---: | ---: | ---: | ---: | --- | --- | --- |
| 1 | RTK / Rust | `cargo test` vs `rtk cargo test` | 0 | 0 | 168,279 | 53 | 100.0% | Yes for success summary. Use raw for test inventory or unusual failures. | Low | Promote for local success-path test runs. |
| 2 | RTK / Rust | `cargo build --bin rtk` vs `rtk cargo build --bin rtk` | 0 | 0 | 4,645 | 103 | 97.8% | Yes. Success summary preserved. | Low | Promote for local cargo builds. |
| 3 | JSON structure | `cargo metadata --no-deps` vs `rtk json --keys-only` | 0 | 0 | 8,421 | 1,431 | 83.0% | Yes for structure. Values intentionally stripped. | Low | Promote for schema/key inspection. |
| 4 | Captured build logs | raw build log vs `rtk log` | 0 | 0 | 4,645 | 102 | 97.8% | Yes for routine scan. Rerun raw for detailed errors. | Low | Promote for captured logs. |
| 5 | Branch diff | `git diff upstream/develop...HEAD` vs `rtk git diff upstream/develop...HEAD` | 0 | 0 | 63,582 | 22,954 | 63.9% | Mostly. Good for scan, raw needed for patch review. | Low | Promote for initial large-diff scan. |
| 6 | Public GitHub API | `gh api "repos/rtk-ai/rtk/pulls?state=open&per_page=30"` vs `rtk gh api ...` | 0 | 0 | 500,582 | 500,582 | 0.0% | Yes, but no compression. | Low/read-only | Do not promote `rtk gh api` alone. Use `gh --jq` or `rtk json`. |
| 7 | Public GitHub API JSON file | raw GitHub PR JSON vs `rtk json --keys-only` | 0 | 0 | 500,582 | 3,155 | 99.4% | Yes for structure. Values intentionally stripped. | Low/read-only | Promote for API structure inspection. |

## Current Readout

- Promoted rows only: 750,154 raw bytes to 27,798 RTK bytes, about 96.3% reduction.
- All successful measured rows including `rtk gh api` passthrough: 1,250,736 raw bytes to 528,380 RTK bytes, about 57.8% reduction.
- `rtk cargo test -- --list` is not useful for test inventory because success output is suppressed.
- Meaningful speed penalty observed: none for promoted rows.
- Meaningful correctness risk observed: `rtk gh api` does not compress raw API JSON by itself.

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
| Large JSON/API output | Use `rtk json --keys-only` on saved JSON, or use raw `gh --jq` for exact fields. | Promote now for structure inspection; do not use `rtk gh api` alone for compression. |
| Noisy build logs | Use `rtk cargo build` or `rtk log` explicitly. | Promote now for local build/log scans. |
| Cargo tests | Use `rtk cargo test` for routine success-path runs. | Use raw for test inventory, debugging, or if RTK output is too compact. |
| Large git diffs | Use `rtk git diff` for initial scan. | Promote now for scan-level review; use raw for final patch review. |
| Compact git/status commands | Use raw first. | Keep raw unless output is large. |
| JS/TS npm scripts | Measure first. | Promote only if output is genuinely noisy. |
| Production-adjacent workflows | Approval required. | Promote only after exact read-only pilot approval. |

## Final Decision

| Decision | Status |
| --- | --- |
| Explicit wrappers globally | Partial yes: `rtk json --keys-only`, `rtk log`, `rtk git diff`, `rtk cargo build`. |
| `rtk gh api` globally | No. Use `gh --jq` or save JSON then run `rtk json --keys-only`. |
| `rtk cargo test` globally | Partial yes for routine local success-path runs; raw for inventory/debugging. |
| Project-local hooks in low-risk repos | Not yet. Need repeated measurements and rollback notes. |
| Global hooks | No by default. |
| Production-adjacent usage | Approval-gated. |
