# Comment-free generated code

Generated Go code carries its meaning in names, types, and structure. The one comment every package carries is its package doc comment.

- Code the agent writes MUST NOT contain comments: no line comments, block comments, doc comments on identifiers, or TODO/FIXME notes. The package doc comment is the only exception.
- The agent MUST express intent through descriptive identifiers, small functions, and named types or constants instead.
- Compiler and tool directives are code, not comments, and MUST be kept where required: `//go:build`, `//go:generate`, `//go:embed`, `//nolint:<linter>`, and `// Code generated ... DO NOT EDIT.` headers.
- The agent MUST preserve existing comments in code it did not write, unless the developer asks to remove them or the commented code is deleted.

## Package doc comments

- Every package the agent creates or changes MUST have a package doc comment directly above its `package` clause, following the `go doc` convention: `// Package <name> ...` for a library package, `// <Command> ...` naming the command for a `main` package.
- A package MUST have exactly one package doc comment, in one file; when the package has a `doc.go`, the comment MUST live there.
- The package doc comment MUST describe what the package provides and its main entry points as the code stands after the agent's change.
- When a change adds, removes, or renames something the package doc comment mentions, or changes what the package is responsible for, the agent MUST update the comment in the same change.
- The agent MUST NOT leave a package doc comment that describes behaviour, types, or functions the package no longer has.
- External test packages (`package <name>_test`) MUST NOT carry a package doc comment.
