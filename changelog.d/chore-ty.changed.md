- The Python scripts pass `uvx ty check` with zero diagnostics: `ty.toml`
  adds the scripts directory as an import root for the sibling `_invocations`
  module and names the tree-sitter packages as allowed unresolved imports. A
  local pre-commit hook runs the same check.
