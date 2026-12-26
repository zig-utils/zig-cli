---
name: cli-development
description: Develop or integrate zig-cli — type-safe, compile-time validated CLI framework for Zig 0.17.1+ with struct-based options, subcommand dispatch with application state/diagnostics, interactive prompts, ANSI styling/tables, middleware, and TOML/JSONC/JSON5 config loading. Use when editing src/cli/, src/prompt/, src/config/, src/root.zig, or examples/.
---

# zig-cli development

`zig-cli` (exported module `zig_cli`, Zig `0.17.1` in `build.zig.zon`) defines
CLIs with Zig structs for compile-time option validation and zero runtime lookup
overhead.

> Note: Ignore generic frontend/stx/pickier boilerplate in legacy root config —
> this repository is a pure-Zig library.

## 1. Architecture map

- Public exports: [`src/root.zig`](../../../src/root.zig) (`Command`, `Context`, `Action`, `ActionWithCode`, `run`)
- CLI engine & parser: [`src/cli/`](../../../src/cli/) (`CommandBuilder.zig`, argument parser, help/error rendering, middleware, ANSI/tables)
- Interactive prompts: [`src/prompt/`](../../../src/prompt/) (text, select, multi-select, password, number, path, confirm, spinner, progress bars)
- Config loader: [`src/config/`](../../../src/config/) (TOML, JSONC, JSON5 schema loading)
- Examples: [`examples/`](../../../examples/)

## 2. Invariants (from recent commits)

- **Own loaded config memory cleanly:** `src/config/` must own loaded keys and
  values and reject malformed TOML/JSONC/JSON5 inputs with typed errors — zero
  panics and zero memory leaks under `std.testing.allocator`.
- **Boolean option ergonomics:** Bool flags accept `true`/`false`, `yes`/`no`,
  `on`/`off`, and `1`/`0`.
- **Typed state & diagnostics:** Preserve passing caller application state and
  structured diagnostics cleanly through command dispatch.

## 3. Commands

```bash
zig build test --summary all
zig build examples
```

## 4. Commit conventions

- Push small conventional commits directly to `origin/main` as the human author,
  with no `Co-Authored-By` trailers.
