# C3 Snippets

Common code snippets for the C3 programming language in Zed.

## Included snippets

- Module and `main` entry point; imports, functions, and type methods
- Structs, bitstructs, unions, generic modules, enums, and interfaces
- Constants, `constset`, aliases, typedefs, and external C functions
- Local variables, dynamic arrays, uninitialized variables, and control flow
- Compile-time typeids, `$` value/type variables, `$Typeof`, `$Typefrom`, `$defined`, `$assert`, `$if`, `$switch`, `$for`, `$foreach`, compile-time ternary, generic functions, and generic aliases
- Optional variables, fault values, `try`, `catch`, rethrow `!`, force unwrap `!!`, `??` defaults, `@try`, `@try_catch`, `defer try`, and `defer catch`
- Macro expression parameters, compile-time parameters, trailing blocks, raw/typed/any vaargs, `$vaarg.len`, indexed vaargs, vaarg splatting, and `$stringify`
- Contract comments with `@param`, `@require`, `@ensure`, `@return`, `@return?`, `@pure`, and macro `$defined` preconditions

The snippet set contains 80 entries. Several bodies were adapted from the upstream MIT-licensed `c3lang/vscode-c3` extension; attribution is in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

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
- Published repository: `https://github.com/SmiteWindows/c3-snippets`; the `extension.toml` repository URL matches this public remote.
