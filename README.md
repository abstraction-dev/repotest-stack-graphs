# repotest-stack-graphs (JavaScript)

Name-resolution test cases for the Abstraction engine's `repotest`: the
JavaScript tests of [github/stack-graphs](https://github.com/github/stack-graphs)
(archived; Apache-2.0 or MIT, see the LICENSE files), moved to the root.
This is a hard test: each file is a small program written to catch a
name-resolution mistake.

The expected answer sits under each name. The caret points at a column of the
line above, and the numbers are the lines of this file where that name is
defined:

```
  b.f;
//^ defined: 13, 9, 3
//  ^ defined: 4
```

- An empty `defined:` means the name must not resolve.
- Many files hold several files of one program, each after a
  `--- path: name.js ---` comment. Line numbers count from the top of the
  whole file. Imports between those parts can't resolve here, so the engine's
  unresolved count is never zero.
- `--- global: ... ---` comments set values for the stack-graphs test runner,
  such as the path a file pretends to have. The engine ignores them.
- Files ending in `.skip` are tests stack-graphs turned off.
