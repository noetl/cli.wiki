# When conditions

How `when:` is evaluated in `--runtime local` (and by anything else that
calls `noetl_executor::evaluate_condition`). The same module also exposes
`evaluate_rhai_condition` for a full Rhai expression; this page documents
the simple template-style evaluator.

`{{ … }}` wrappers are optional. Variable names in the expression are
substituted from the step context before the operators run. Values are
quoted on substitution, so an `and` or `or` inside a value stays data.
A value that already contains a quote is left bare, because wrapping it
would end the atom at that quote.

## Operators and precedence

Supported forms:

- `var == "value"` / `var != "value"`
- `'value' in var` — substring (or list membership when the right-hand
  side is a bracketed list)
- `var not in [a, b]` — list membership when the right-hand side is a
  bracketed list; otherwise the negation of substring `in`
- `not expr` — unary
- `var` — truthy check
- compounds of those joined by `and` / `or`

Precedence matches Jinja / Python, and the Jinja expression the server
renders for the same `when:`: comparisons bind tightest, then `not`,
then `and`, then `or`. Parentheses group.

`and` / `or` (and `==` / `!=` / `in` / `not in`) split only outside
quoted strings and `()` / `[]` / `{}`, so `name == "a and b"` and
`x in ["a and b"]` stay one clause.

## Releases

- **[v6.4.4](https://github.com/noetl/cli/releases/tag/v6.4.4)** ([#119](https://github.com/noetl/cli/pull/119),
  fixes [#112](https://github.com/noetl/cli/issues/112)): a compound
  `and` / `or` used to miss the comparison arms (splitting
  `a == "x" and b == "y"` on `==` yields three pieces) and fall through
  to the truthy check, so a false compound still fired the arc.
- **[v6.4.5](https://github.com/noetl/cli/releases/tag/v6.4.5)** ([#120](https://github.com/noetl/cli/pull/120)):
  unary `not`, `not in`, and the quote- and bracket-aware split.

The evaluator lives in `executor/src/condition.rs` (`noetl-executor`
0.15.3 as of v6.4.5).
