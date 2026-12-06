# AGENTS.md

Instructions for coding agents. `CLAUDE.md` is a symlink to this file.

Read [CONTRIBUTING.md](CONTRIBUTING.md) before you change anything: its rules for setup, tests and commits apply to agents too.

Run `mise run hooks` before the first commit, and never bypass the hooks with `--no-verify`.

## Architecture

The public API is one top-level method, `hostlist_expression(expression, separator = [":", "-"])`, in `lib/hostlist_expression.rb`. It delegates to `HostlistExpression.expand`, and the module keeps the helpers private so no further methods land on `Object`. The spec describes the top-level method, which is why `RSpec/DescribeClass` is disabled.

How expansion works:

- Always returns an Array. Input that doesn't look like a hostlist expression comes back as a single-element Array.
- Each `[...]` bracket group is processed in order. Its content is split on `,` into sequence items, and each item is split on the separator characters into a range.
- A range must be all numeric, all single uppercase letters, or all single lowercase letters. Anything else raises a plain `RuntimeError`. Bounds are sorted, so `[9-1]` equals `[1-9]`.
- Zero padding applies only when a bound has a leading zero (`[01-99]`, `[1-010]`). The width is the longest bound.
- The cartesian product is built by replacing each bracket group in every partial host. The result is de-duplicated with `uniq`.
