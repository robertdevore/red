# Kujo grammar

The generated parser (ABI 14), parser header, license and highlighting query
come from [kujolang/tree-sitter-kujo](https://github.com/kujolang/tree-sitter-kujo/tree/e06f0d6defaa111d90d342020efe2837cc6e3da3)
at `e06f0d6defaa111d90d342020efe2837cc6e3da3`. Red supplies the Rust
binding, build script and indentation rules, and adapts the highlighting query
to its theme scopes.

To update, copy `src/parser.c`, `src/tree_sitter/parser.h` and `LICENSE`
from the new revision. Refresh `licenses/tree-sitter-kujo-MIT.txt` and
compare upstream `queries/highlights.scm` with `src/queries/highlights/kujo.scm`.
Preserve Red's literal and parameter scopes and avoid a blanket identifier
capture. Update the pin and run `cargo test --lib kujo` and
`cargo test --lib syntax_indent`.
