# Go playbook

## Golden rules

- Handle every error explicitly. `if err != nil` is the idiom; never `_ =` an error you haven't reasoned about.
- `gofmt` is settled, not configurable — run it. Formatting is not a matter of taste in Go.
- Accept interfaces, return concrete types. Keep interfaces small and defined by the consumer, not the producer.
- A goroutine you start is one you must be able to stop: pass `context.Context`, respect cancellation, don't leak.
- Confirm the Go version (`go version`, the `go` directive in `go.mod`) before using generics, `min`/`max`, or range-over-func.

## 1. Idioms and style

`MixedCaps`/`mixedCaps`, never underscores; exported identifiers start capitalized, unexported lowercase — that IS the visibility system. Short names in short scopes (`i`, `r`, `buf`), longer names for package-level API. Return `error` as the last value. `defer` for cleanup right after acquisition. Zero values are useful — a `nil` slice is appendable, a zero `sync.Mutex` is ready, a zero `bytes.Buffer` works — design types so the zero value is valid. Small interfaces (`io.Reader`, one to three methods). Composition via struct embedding, never inheritance. `context.Context` as the first parameter of anything I/O-bound. Prefer the rich stdlib; reach for goroutines only with a clear ownership and lifetime story.

## 2. Toolchain

`go build`, `go test`, `go run`, `go vet`, `go mod tidy` are the core. Format with `gofmt`/`go fmt` — canonical and non-negotiable. Lint with **staticcheck** and/or **golangci-lint** (an aggregator). The **race detector** (`go test -race`) is essential for any concurrent code — run it in CI. Modules via `go.mod`/`go.sum`, both committed. One-line verify: `gofmt -l . && go vet ./... && go test ./... -race`. `go test ./... -cover` for coverage; `go build ./...` compiles everything.

## 3. Error handling

Errors are values — returned, not thrown. Wrap to preserve context and the chain: `fmt.Errorf("loading config: %w", err)`; inspect with `errors.Is` (sentinel match) and `errors.As` (type match). Don't discard errors with `_`, and don't just log-and-continue if the caller needs to decide. `panic` is for programmer bugs and truly unrecoverable states, not expected failure; `recover` belongs at a boundary (a top-level HTTP handler), not as general control flow. Define sentinel errors (`var ErrNotFound = errors.New("not found")`) or typed errors so callers can branch.

## 4. Footguns

- **Loop-variable capture** (pre-Go 1.22): `for _, v := range xs { go func(){ use(v) }() }` all saw the final `v`. Go 1.22 gives each iteration a fresh variable — but check the `go.mod` version; older modules still have the old behavior.
- **Typed nil in an interface**: a `nil` `*T` stored in an interface makes `iface != nil` **true**. The classic "why isn't my nil nil" bug.
- **Writing a nil map panics** (reading is fine). `make(map...)` before writing.
- **Slice aliasing**: slices share a backing array; `append` may or may not reallocate, so a mutation through one slice can surprise another. `copy` when you need independence.
- **Goroutine leaks**: a goroutine blocked on a channel nobody closes lives forever. Always give it a stop path (context cancel / closed channel).
- **Deferred `Close()` on a writer** swallows the flush error — capture and check it for files you write.
- **`err` shadowing**: `x, err := ...` in an inner scope creates a new `err`, hiding the outer one.
- **`range` copies each element** — mutating the loop value doesn't change the slice; index it to mutate.
- **Unbuffered channel send blocks** until a receiver exists; misjudging this deadlocks.
- **Data races** on shared maps/variables — synchronize with a mutex or a channel; `-race` finds them.
- **`defer` in a loop** stacks until the function returns (not the loop iteration); `time.After` in a hot loop leaks timers.

## 5. Testing

Stdlib `testing`: `func TestX(t *testing.T)`, table-driven with subtests via `t.Run(name, func(t *testing.T){...})`. `t.Parallel()` where the case is independent. `t.TempDir()` and `t.Cleanup()` for setup/teardown. Assertions are plain `if got != want { t.Errorf(...) }` — `testify` only if the repo already uses it (stdlib-only is common and idiomatic). Benchmarks: `func BenchmarkX(b *testing.B)`. Fuzzing: `func FuzzX(f *testing.F)` (1.18+) for parsers and untrusted input. Black-box test via an external `_test` package to exercise the exported surface. Always run the suite with `-race`.

## 6. Security

Parameterize SQL with `database/sql` placeholders (`$1`/`?`) — never `fmt.Sprintf` into a query. Use `html/template` (contextual auto-escaping) for HTML, not `text/template`. `os/exec` with an argument slice (`exec.Command("git", "clone", url)`), never `sh -c` with interpolation. Validate external input; cap body sizes with `http.MaxBytesReader`. Don't ignore errors on security-relevant paths (a skipped auth-check error fails open). Use `crypto/*` stdlib primitives; never roll crypto. Run **`govulncheck`** — it reports known vulnerabilities in dependencies and the standard library actually reachable from your code.

## 7. Versions

Check `go version` and the `go` directive in `go.mod` before using recent syntax. Milestones: **1.11** modules; **1.13** error wrapping (`%w`, `errors.Is`/`As`); **1.16** `embed`, `io/fs`; **1.18** generics and fuzzing; **1.21** `min`/`max`/`clear` builtins, `log/slog`, `slices`/`maps` packages; **1.22** per-iteration loop variables and `for i := range n`; **1.23** range-over-func iterators; **1.24** generic type aliases. The current release line is **1.26** (Feb 2026). A generic on a 1.17 module won't compile, and range-over-func needs 1.23 — confirm the module's version before relying on a feature.

## 8. Pre-handoff checklist

- [ ] `gofmt -l .` empty and `go vet ./...` clean; staticcheck/golangci-lint if configured
- [ ] `go test ./... -race` green
- [ ] Every error checked; wrapped with `%w` where context helps; none silently `_`
- [ ] Goroutines have a stop path; `context` plumbed through and honored
- [ ] No nil-map writes, no loop-capture bug on an old `go.mod`, no leaked files/goroutines
- [ ] Parameterized SQL; `html/template` for HTML; `govulncheck` run
- [ ] Syntax within the module's declared Go version
