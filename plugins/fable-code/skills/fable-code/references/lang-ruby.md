# Ruby playbook

## Golden rules

- Ruby optimizes for readability and developer joy — write expressive, conventional code; the community style guide is strong, follow it.
- `nil` is the recurring hazard: guard with `&.`, `nil?`, `fetch`, and `dig`.
- Almost everything is a mutable object — `freeze` constants and be wary of shared mutable state passed by reference.
- Prefer blocks and iterators (`each`/`map`/`select`) over index loops; let `Enumerable` do the work.
- Confirm the Ruby version and framework (Rails?) before relying on recent syntax.

## 1. Idioms and style

`snake_case` methods/vars, `CamelCase` classes/modules, `SCREAMING_SNAKE` constants. `?`-suffixed predicates (`empty?`), `!`-suffixed bang methods (in-place/dangerous). Blocks: `do...end` multi-line, `{ }` single-line. Everything is an expression — the last evaluated value is the implicit return. **Truthiness**: only `nil` and `false` are falsy; `0` and `""` are truthy (unlike C/JS). Duck typing — prefer "responds to" over "is a". `attr_reader`/`attr_accessor`. Guard clauses (`return unless valid?`). Safe navigation `&.`. `fetch` (raises on missing) over `[]` when a key must exist; `dig` for nested access. Symbols for identifiers. Follow the community Ruby Style Guide (RuboCop encodes it).

## 2. Toolchain

**Bundler** manages gems via `Gemfile`/`Gemfile.lock` (both committed): `bundle install`, `bundle exec`. A version manager (rbenv / asdf / mise) pins the Ruby. Lint and format with **RuboCop** (`rubocop -a` autocorrects). Test with **RSpec** (dominant) or **Minitest** (stdlib). Optional typing with **Sorbet** or **RBS**/Steep. Verify: `bundle exec rubocop && bundle exec rspec`. Rails projects add `rails`/`rake` and their own generators and test tasks.

## 3. Error handling

`begin/rescue/ensure/end`. `rescue` specific classes (subclasses of `StandardError`); a bare `rescue` catches `StandardError` — acceptable narrowly, but **never `rescue Exception`** (that swallows `SignalException`, `NoMemoryError`, and Ctrl-C). Raise with `raise MyError, "message"`. `ensure` for cleanup that must always run. Custom errors subclass `StandardError`. `retry` (bounded) for transient failures. Don't rescue-and-ignore, and don't return `nil` as a disguised error code — raise, or return an explicit result.

## 4. Footguns

- **`nil` errors**: `NoMethodError: undefined method 'x' for nil` is the classic. Reach for `&.`, `nil?`, `dig`, `fetch`.
- **Truthiness**: only `nil`/`false` are falsy — `if count` fires on a legitimate `0`, and `""`/`[]` are truthy.
- **Shared mutable state**: strings/arrays/hashes are mutable and passed by reference. `freeze` shared constants; add the `# frozen_string_literal: true` magic comment.
- **Equality trio**: `==` (value), `equal?` (identity), `eql?` (hash equality). Override `==`, `eql?`, and `hash` together or hash lookups break.
- **Bang vs non-bang**: `map!` mutates in place and returns the receiver; `map` returns a new array. Confusing them corrupts data or discards the result.
- **`and`/`or` vs `&&`/`||`**: the word forms have very low precedence — `x = a or b` parses as `(x = a) or b`. Use `&&`/`||`.
- **`return` inside a block/proc** returns from the enclosing method (a lambda differs) — a control-flow surprise.
- **Integer division**: `5 / 2 == 2`; use `.fdiv(2)` or a float operand.
- **`Hash.new([])`** shares one array across all keys — use `Hash.new { |h, k| h[k] = [] }`.
- **Monkey-patching** core classes leaks globally; scope it with refinements.
- **Symbol vs string hash keys**: plain Ruby treats them as different keys (Rails' `HashWithIndifferentAccess` papers over it).

## 5. Testing

RSpec (`describe`/`context`/`it`, `expect(x).to eq(...)`, `let`, `before`, `subject`) or Minitest (`assert_equal`). Stub/mock with RSpec doubles (`double`, `allow(...).to receive`, `expect(...).to receive`) or Mocha — at your own seam, not deep in a gem. `raise_error` matcher for failure paths. **FactoryBot** for test data in Rails; **WebMock**/**VCR** to stub HTTP. RSpec randomizes order — keep the suite green under random seed (order-dependence is a bug). Test the `nil` and error branches, not just the happy path.

## 6. Security

In Rails, lean on the framework's protections: parameterized queries via ActiveRecord — never interpolate into `where("name = #{x}")`; use `where("name = ?", x)` or the hash form. Strong parameters, CSRF tokens, and auto-escaping in templates (don't `raw`/`html_safe` untrusted data → XSS). **Never `eval`, or `send` with untrusted input** — `send` can invoke any method, including private ones; use `public_send` against an allowlist. No `Marshal.load` or `YAML.load` on untrusted data (remote code execution) — use `YAML.safe_load` or JSON. Run **`bundler-audit`** and, for Rails, **`brakeman`** in CI. Keep secrets in encrypted credentials / env, not source.

## 7. Versions

Check `ruby -v` and the `Gemfile` / `.ruby-version`. Milestones: **2.x** keyword arguments, refinements; **2.7** pattern matching (then experimental), numbered block params (`_1`); **3.0** (2020) Ractors, a fiber scheduler, major performance work; **3.1–3.4** pattern matching stabilized, the `it` implicit block parameter, YJIT maturing (3.4 shipped Dec 2024). **Ruby 4.0** (Dec 25, 2025 — the 30th anniversary) adds the **ZJIT** next-generation JIT, experimental **"Ruby Box"** isolation, and promotes `Set` and `Pathname` to core classes (no `require` needed). The keyword-argument separation between 2.7 and 3.0 broke a lot of code — mind it on upgrades. Rails versions couple to Ruby versions; check both before using new syntax.

## 8. Pre-handoff checklist

- [ ] RuboCop clean; `rspec`/`rake test` green under a random seed
- [ ] `nil` guarded (`&.`/`fetch`/`dig`); `0`/`""` truthiness accounted for
- [ ] Bang vs non-bang methods correct; no unintended in-place mutation
- [ ] `&&`/`||` not `and`/`or`; shared constants frozen
- [ ] SQL via parameterized ActiveRecord; no `eval`/`send`/`YAML.load`/`Marshal.load` on untrusted input
- [ ] `brakeman`/`bundler-audit` run (Rails); secrets out of source
- [ ] Syntax within the Ruby (and Rails) version
