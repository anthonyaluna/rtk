# RTK Global Token Savings Plan

Date: 2026-06-06
Status: Proposed operating plan. Not approval for global hooks.

## Recommendation

Use RTK globally as an operating habit, not as a global automatic hook yet.

Default to explicit RTK wrappers for noisy local commands. Keep global hooks off. Add project-local hooks only after repo-specific measurement proves savings, correctness, and a clean rollback path.

## What RTK Should Handle

Use RTK first for:

- Large JSON or API output: `rtk json`, `rtk json --keys-only`, `rtk gh api`.
- Noisy logs: `rtk log`.
- Verbose build and test commands: `rtk cargo test`, `rtk cargo build`, noisy package-manager logs.
- Large diffs when a compact summary is enough: `rtk git diff`.

Use raw commands first for:

- Short status checks: `git status --short`, `git branch`, `git diff --check`.
- Security-sensitive debugging where full diagnostics matter.
- External mutation commands.
- Production-adjacent workflows unless Anthony approves the exact command list.

## Repo Policy

| Repo type | RTK policy |
| --- | --- |
| Low-risk local dev repos | Explicit RTK wrappers allowed. Hooks can be piloted. |
| Internal/business tooling | Explicit wrappers first. Hooks only after measurement. |
| Production-adjacent repos | Approval required per command list. No hooks by default. |
| External mutation workflows | No RTK automation without explicit approval. |

## Hook Policy

- Global hooks: no.
- Project-local hooks: pilot only.
- Hermes, Pi, and OpenCode hooks: only after confirming the local safety patch is present and measuring the repo.
- Every hook pilot must include an uninstall command and rollback note.

## Measurement Standard

For each candidate repo or workflow, capture:

- Command.
- Raw exit code.
- RTK exit code.
- Raw bytes.
- RTK bytes.
- Approximate token savings.
- Whether important diagnostics were preserved.
- Whether the command was read-only or mutating.

Approve wider use only when:

- Exit codes match.
- Diagnostics are sufficient.
- Savings are material.
- The workflow is not production-adjacent, or Anthony approved the exact commands.

## Global Codex Instruction Snippet

Paste this into Anthony's global Codex operating rules:

```markdown
## RTK token savings

Use RTK to reduce token burn when command output is expected to be large, repetitive, or mostly diagnostic noise.

Default to RTK for:

- Large JSON/API inspection: `rtk json`, `rtk json --keys-only`, `rtk gh api`.
- Noisy logs: `rtk log`.
- Verbose local build/test output: `rtk cargo test`, `rtk cargo build`, and similar high-output commands.
- Large diffs when a compact summary is enough: `rtk git diff`.

Use raw commands for:

- Short status checks such as `git status --short`, `git branch`, and `git diff --check`.
- Debugging where full diagnostics are needed.
- Commands that mutate external systems.
- Production-adjacent workflows unless Anthony approved the exact command list.

Do not enable global RTK hooks by default.

Use project-local hooks only after measuring that repo's before/after savings, confirming exit-code correctness, confirming diagnostics are preserved, and documenting the uninstall path.

Never use RTK to hide risk. If RTK output is too compact to make a safe decision, rerun the command raw or with a narrower command.
```

## Next Step

Run a 7-day explicit-wrapper pilot across common Codex work:

- RTK repo / Rust builds.
- JS/TS app workflows.
- JSON/API-heavy workflows.
- One production-adjacent read-only workflow only after Anthony approves exact commands.

At the end, decide whether any repo deserves project-local hooks.
