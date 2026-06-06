# OpenCode Hooks

> Part of [`hooks/`](../README.md) — see also [`src/hooks/`](../../src/hooks/README.md) for installation code

## Specifics

- TypeScript plugin using the zx library (not a shell hook)
- Intercepts `tool.execute.before` events, calls `rtk rewrite` as a subprocess
- Uses `.quiet().nothrow()` to silently ignore failures
- Mutates `args.command` in-place only when `rtk rewrite` exits with code `0` and the rewrite differs from original
- Passes ask/default rewrites through unchanged because this plugin does not prove or control OpenCode's host approval ordering
- Installed to `~/.config/opencode/plugins/rtk.ts` by `rtk init -g --opencode`
