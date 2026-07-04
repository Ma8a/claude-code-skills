# Groovy playbook

## Golden rules

- Know which Groovy you're writing: application code, Gradle build DSL, or Jenkins pipeline — idioms, available APIs, and sandboxes differ sharply.
- Prefer `@CompileStatic` (or at least `@TypeChecked`) in application code — dynamic `def` turns typos into runtime surprises.
- Groovy truth bites Java developers: `""`, empty collections, `0`, and `null` are all falsy. Audit every bare `if (x)`.
- `==` means `.equals()` (value equality); identity is `.is()`. The exact reverse of the Java reflex.
- In Jenkins, keep logic out of the Jenkinsfile — thin pipeline, real code in shared libraries where it can be tested.

## 1. Idioms and style

Java-compatible base: `camelCase` members, `PascalCase` classes. Closures are the idiom (`list.findAll { it.active }.collect { it.name }`); `it` for single params. GStrings `"Hello ${name}"` interpolate; single quotes are plain strings. Safe navigation `?.`, Elvis `?:` (mind falsy legitimate values), spread `*.`. Literal lists `[1, 2]` and maps `[key: value]`. AST transforms replace boilerplate: `@Canonical`, `@Immutable`, `@ToString`, `@Builder`. Traits for composition. Power asserts (`assert x == 3` prints every sub-expression on failure) — Groovy's best teaching tool. In Gradle: prefer the typed APIs (`tasks.register`) over dynamic magic; in Jenkins: declarative pipeline over scripted unless you need the escape hatch.

## 2. Toolchain

Build with **Gradle** or Maven; lint with **CodeNarc**; format via IDE/Spotless. Test with **Spock** — the framework that alone justifies Groovy (see §5). REPL: `groovysh`/`groovyConsole`. Jenkins pipelines: **Jenkins Pipeline Unit** for offline tests, shared libraries under `vars/`/`src/` with their own test suite. Gradle build logic: `./gradlew` wrapper always; **Gradle TestKit** to test plugins/build logic. Verify (app code): `./gradlew codenarcMain test`. Know whose Groovy runtime you're on — standalone, Gradle-embedded, or Jenkins-embedded — before using any newer language feature.

## 3. Error handling

Exceptions as in Java, with one big difference: Groovy treats **all exceptions as unchecked** — nothing forces `throws` declarations, so document what escapes. Catch specific types; `try/catch/finally` and try-with-resources both work (or `withCloseable`/`withStream`). In Gradle, fail with `throw new GradleException("clear message")` — build errors are UI. In Jenkins pipelines: `catchError`/`warnError` blocks control stage vs build status; `post { failure { ... } }` for notifications; a bare failing `sh` step fails the stage — check `returnStatus: true` when a nonzero exit is expected data, not an error.

## 4. Footguns

- **Groovy truth**: `if (str)` is false for `""`, `if (list)` false for `[]`, `if (n)` false for `0`. A legitimate zero or empty string falls into the else branch.
- **Elvis on falsy values**: `count ?: 10` replaces a legitimate `0` with 10 — the truthiness trap wearing a default.
- **GString is not String**: `"a${x}"` is a `GString` — as a map key it won't match the `String` `"ax"` (different classes, different hashCodes). Call `.toString()` at boundaries.
- **`==` vs `.is()`**: `==` compares values (`equals`); reference identity needs `.is()`. Java instincts inverted.
- **`def` everywhere**: dynamic dispatch resolves at runtime — a typo'd property is a `MissingPropertyException` in production, not a compile error. `@CompileStatic` where correctness matters.
- **Division returns BigDecimal**: `1 / 2` is `0.5` (not integer 0); integer division is `1.intdiv(2)`. Surprises porting Java math.
- **Closure `delegate` vs `owner`**: DSLs rebind `delegate` (that's how Gradle/Jenkins DSLs work) — name resolution depends on `resolveStrategy`; a name that "isn't there" may resolve against the delegate.
- **Runtime multimethods**: Groovy picks overloads by *runtime* types where Java picks by static types — same code, different method chosen.
- **Jenkins CPS**: pipeline code is CPS-transformed — non-serializable locals break at checkpoint, and some idioms silently misbehave; `@NonCPS` for pure helpers, keep pipeline state serializable.
- **Jenkins Groovy is old**: the pipeline sandbox runs a frozen, restricted 2.4-era dialect — modern Groovy features and unapproved methods won't fly.

## 5. Testing

**Spock** is the reason to be here: `given:/when:/then:` blocks, and `where:` **data tables** — the cleanest table-driven tests in any ecosystem (`a | b || result` rows, `@Unroll` names each case). Built-in mocks/stubs (`Mock()`, `Stub()`, interaction assertions `1 * service.send(_)`). Power asserts show every intermediate value on failure. Spock tests Java and Kotlin code happily — worth adopting even in mixed repos. For Jenkins: Jenkins Pipeline Unit executes Jenkinsfiles/shared libraries offline with stubbed steps; assert the call stack. For Gradle plugins: TestKit runs real builds against fixture projects. Test the Groovy-truth edges (0, "", empty) explicitly.

## 6. Security

JVM baseline applies: parameterized SQL (`groovy.sql.Sql` supports placeholders — `sql.rows('... WHERE id = ?', [id])`; never GString-interpolate values into queries, and mind that `Sql` treats GStrings specially), no native deserialization of untrusted bytes, validate inputs. **Never `Eval`/`GroovyShell.evaluate` on untrusted input** — it's code execution; the Jenkins script sandbox has a long escape history, so treat script-approval as a real gate. In Jenkins: `sh "deploy ${userInput}"` is command injection — pass user data via environment variables and single-quoted shell, never interpolation; credentials via `credentials()`/`withCredentials` (masked) and never echoed or string-built. Don't commit secrets in `gradle.properties`; audit dependencies as any JVM project.

## 7. Versions

Standalone Groovy: **2.4** the long-lived legacy line; **3.0** (2020) the Parrot parser — Java-style lambdas, `var`, do/while; **4.0** (2022, `org.apache.groovy`) — records, sealed types, switch expressions, built-in TOML/YAML; **5.x** landing 2025–2026. But embedded runtimes rule the real world: **Gradle** ships its own Groovy (3.x through Gradle 7–8; 4.x with Gradle 9) and **Jenkins** pipelines run a restricted 2.4-era dialect regardless of what's installed. Check `groovy --version`, `gradle --version`, and assume Jenkinsfiles are stuck in the past. New Gradle builds increasingly default to the Kotlin DSL — match the repo, don't convert unilaterally.

## 8. Pre-handoff checklist

- [ ] CodeNarc clean; Spock suite green, data-table cases covering the edges
- [ ] `@CompileStatic`/`@TypeChecked` on code where a typo must not reach runtime
- [ ] Groovy-truth audit: no bare `if (x)` where `0`/`""`/empty are legitimate; no Elvis clobbering falsy values
- [ ] No GString map keys or GString-built SQL; `.toString()` at string boundaries; queries parameterized
- [ ] Jenkins: logic in tested shared libraries; `@NonCPS` where needed; no interpolated `sh` with external input; credentials masked
- [ ] No `Eval`/`GroovyShell` on untrusted input
- [ ] Language features within the actual runtime (standalone vs Gradle-embedded vs Jenkins 2.4-era)
