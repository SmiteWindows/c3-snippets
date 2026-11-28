# C3 Snippets

Common code snippets for the C3 programming language in Zed.

## Included snippets

- Module and `main` entry point
- Imports, functions, and type methods
- Structs, generic modules, enums, and interfaces
- Constants, aliases, macros
- Optional results, excuse declarations, and catch branches
- `defer`, `for`, `foreach`, and `switch`

## Layout

```text
extension.toml
snippets/
  c3.json
```

The snippet file is matched to the **C3** language by its lowercase scope name, `c3.json`.

## Install as a dev extension

1. In Zed, run `zed: install dev extension`.
2. Select this repository directory (`c3-snippets`).
3. Open a `.c3` file and trigger completion to use the snippet prefixes.

## Notes

- This extension provides snippets only; install a separate C3 language extension for grammar, highlighting, and LSP support.
- `repository` in `extension.toml` points to the planned `SmiteWindows/c3-snippets` GitHub repository; create that remote before publishing.
