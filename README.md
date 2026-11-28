# C3 Snippets

Common code snippets for the C3 programming language in Zed.

## Included snippets

- Module and `main` entry point
- Imports, functions, and type methods
- Structs, bitstructs, unions, generic modules, enums, and interfaces
- Constants, `constset`, aliases, typedefs, and external C functions
- Local variables, dynamic arrays, and uninitialized variables
- Excuse declarations, optional results, and catch branches
- `if`, `else if`, `else`, `case`, `while`, `do-while`, `for`, `foreach`, `switch`, `defer`, and `macro`

The snippet set now contains 35 entries. Several bodies were adapted from the upstream MIT-licensed `c3lang/vscode-c3` extension; attribution is in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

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
