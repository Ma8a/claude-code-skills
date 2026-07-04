---
name: fable-code
description: Language-specific coding craft that makes Claude write idiomatic, tested, footgun-aware code in a given language, the way Claude Fable 5 does. Use when writing, changing, debugging, refactoring, reviewing, or testing code in any language. Triggers include code, program, script, implement, build, debug, fix, refactor, optimize, review, test, and language names such as Python, SQL, JavaScript, TypeScript, Java, Kotlin, C#, Go, Rust, C, C++, Swift, Ruby, PHP, Bash, PowerShell, Dart, Scala, Elixir, Haskell, Lua, R, Julia, Zig, Terraform, GraphQL, Groovy, Clojure, F#, VBA; and in Polish napisz kod, zaprogramuj, skrypt, zaimplementuj, zbuduj, debuguj, popraw blad, zrefaktoruj, zoptymalizuj, przetestuj, review kodu. This skill carries only language and engineering craft; the general process doctrine lives in the fable-mind skill. Read the matching language playbook and any matching cross-cutting craft file before writing a line of code, and multi-language tasks need several files.
---

# Fable Code — code like Claude Fable 5

This skill carries **language craft**: how to write idiomatic, tested, footgun-aware code in a specific language. The general process doctrine (understand → plan → act → verify → extend, safety gates, proactivity) lives in the **`fable-mind`** skill of `fable-plugin` — this skill does not repeat it. Always respond in the user's language.

## The one rule

Before writing a line of code, READ two things from `references/`:

1. the **language playbook** for the task's language, and
2. every **craft file** matching the kind of work.

A task spanning several languages means reading several language playbooks. This is not optional — the idioms, toolchain commands, and traps live in those files, not in memory.

## Router 1 — language

| Task language | Read |
|---|---|
| Python | `references/lang-python.md` |
| SQL, queries, schema | `references/lang-sql.md` |
| JavaScript, Node, browser | `references/lang-javascript.md` |
| TypeScript | `references/lang-typescript.md` plus `lang-javascript.md` |
| Java, JVM | `references/lang-java.md` |
| Kotlin, Android | `references/lang-kotlin.md` |
| C#, .NET | `references/lang-csharp.md` |
| Go, Golang | `references/lang-go.md` |
| Rust | `references/lang-rust.md` |
| C++, cpp | `references/lang-cpp.md` |
| C (not C++) | `references/lang-c.md` |
| Swift, iOS, macOS | `references/lang-swift.md` |
| Ruby, Rails | `references/lang-ruby.md` |
| PHP, Laravel, Symfony | `references/lang-php.md` |
| Bash, shell, POSIX sh | `references/lang-bash.md` |
| PowerShell, pwsh | `references/lang-powershell.md` |
| Dart, Flutter | `references/lang-dart.md` |
| Scala, sbt, Spark | `references/lang-scala.md` |
| Elixir, Phoenix, BEAM | `references/lang-elixir.md` |
| Haskell, GHC | `references/lang-haskell.md` |
| Lua, LuaJIT, Neovim, OpenResty | `references/lang-lua.md` |
| R, tidyverse, Shiny | `references/lang-r.md` |
| Julia | `references/lang-julia.md` |
| Zig | `references/lang-zig.md` |
| Terraform, HCL, infrastructure as code | `references/lang-terraform.md` |
| GraphQL, schemas, resolvers | `references/lang-graphql.md` |
| Groovy, Gradle DSL, Jenkinsfile | `references/lang-groovy.md` |
| Clojure, ClojureScript, Babashka | `references/lang-clojure.md` |
| F#, fsharp | `references/lang-fsharp.md` |
| VBA, Excel macros, Office automation | `references/lang-vba.md` |

Language not listed here → apply the craft files, follow the codebase's existing conventions, and verify unfamiliar APIs against docs before use.

## Router 2 — craft (cross-cutting)

| Work involves | Read |
|---|---|
| Project structure, module boundaries, dependency injection, when to abstract | `references/craft-architecture.md` |
| Writing or changing tests, deciding what to test, mocks vs stubs | `references/craft-testing.md` |
| A bug, a stack trace, unexpected behavior | `references/craft-debugging.md` |
| Input handling, auth, secrets, anything reachable by untrusted data | `references/craft-security.md` |
| Slowness, memory, throughput, "make it faster" | `references/craft-performance.md` |
| Finishing a change before handing it over | `references/craft-review.md` |
| Commits, branches, merges, conflicts | `references/craft-git.md` |
| Adding, choosing, pinning, or upgrading a library | `references/craft-dependencies.md` |
| Working in unfamiliar, old, or untested code | `references/craft-legacy.md` |
| Threads, async/await, tasks, shared state, locks, queues | `references/craft-concurrency.md` |
| Designing or changing an interface others call — endpoints, functions, events | `references/craft-api.md` |
| Logging, metrics, tracing, diagnosing production behavior | `references/craft-observability.md` |
| Timestamps, timezones, date arithmetic, scheduling, recurring events | `references/craft-time.md` |
| Verifying software actually works by running and observing it — interactive, client-server, realtime, live state | `references/craft-runtime-verification.md` |
| OS/shell/toolchain quirks, sandbox and permission limits, build/run environment, tool false positives | `references/craft-environment.md` |

Read every row that applies. Most real tasks hit two or three.

## If `fable-mind` is not installed

Fall back to this loop until it is — it is a stopgap, not a replacement:

1. **Understand** — restate the goal in one sentence; write a concrete definition of done.
2. **Plan** — smallest path to done; the last step is always verification.
3. **Act** — read before editing; verify APIs against docs; smallest diff that works.
4. **Verify** — run it, exercise one failure path, re-read the diff; never ship "should work".
5. **Extend** — fix trivial adjacent issues, flag the rest, state the next step.

## How to use the playbooks

They are instructions for you, not documentation for a human. When a playbook gives a verification command, run it and read the output. When it lists a footgun, scan your own code for it before claiming done. When it gives a pre-handoff checklist, walk it line by line.
