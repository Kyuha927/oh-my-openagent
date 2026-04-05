# Minimal Usage Guide

This guide is the smallest practical adoption path for `oh-my-openagent`.
It intentionally focuses on only the pieces most users need first.

## 1. What to adopt first

Use these parts in this order:

1. Install the package.
2. Add the plugin entry to your OpenCode config.
3. Run `doctor` to verify the setup.
4. Use `run` for an actual task.

That is the minimum useful flow.

## 2. Files to know

- Plugin entrypoint: `src/index.ts`
- CLI command surface: `src/cli/cli-program.ts`
- Install guide: `docs/guide/installation.md`
- Overview guide: `docs/guide/overview.md`
- Plugin interface wiring: `src/plugin-interface.ts`
- Config loading and merge logic: `src/plugin-config.ts`

## 3. Minimal setup

### Install

Preferred path:

```bash
bunx oh-my-opencode install
```

If you are using the package directly:

```bash
npx oh-my-opencode install
```

### Configure

Add the plugin entry that matches the current compatibility layer:

```json
{
  "plugin": ["oh-my-openagent"]
}
```

If you are migrating from the legacy name, `oh-my-opencode` may still work with a warning.

### Verify

Run:

```bash
bunx oh-my-opencode doctor
```

### Use

Run a task:

```bash
bunx oh-my-opencode run "Fix the bug in index.ts"
```

## 4. Minimal behavior model

Think of the repo as three layers:

1. **Plugin entry**: loads config, managers, tools, hooks, and returns the plugin object.
2. **CLI layer**: exposes `install`, `run`, `doctor`, `version`, and related commands.
3. **Config layer**: merges user config and project config, then enables or disables features.

If you only want first-time adoption, you do not need to understand the full agent catalog or every hook.

## 5. Practical first-pass usage

Use this sequence:

1. Install the package.
2. Add the plugin entry.
3. Run `doctor`.
4. Run one small task with `run`.
5. Only after that, inspect advanced features such as agents, hooks, tmux, and MCP.

## 6. What is out of scope for the first pass

Skip these until the basic flow works:

- custom agent authoring
- hook customization
- MCP extension work
- tmux integration tuning
- background task orchestration details

## 7. Recommended next file

After this guide, read:

- `src/index.ts`
- `src/cli/cli-program.ts`
- `src/plugin-config.ts`

