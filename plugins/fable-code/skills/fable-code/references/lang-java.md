# Java playbook

## Golden rules

- Favor immutability: `final` fields, `record` for data, unmodifiable collections. Shared mutable state is where concurrency bugs live.
- Program to interfaces (`List`, `Map`), not implementations (`ArrayList`, `HashMap`).
- Never swallow an exception. `catch (Exception e) {}` is a crime scene with no body.
- Close every resource with try-with-resources. Manual `finally` close is error-prone and outdated.
- Confirm the JDK version — the language moved fast after 8; features gate hard on it.

## 1. Idioms and style

Standard conventions: `camelCase` methods/fields, `PascalCase` types, `UPPER_SNAKE` constants, packages lowercase. Use `record` for immutable data carriers, `var` for obvious local types (not for public API), enhanced `switch` expressions and pattern matching, sealed classes for closed hierarchies. Streams for transformations (`stream().filter().map().collect()`) but a plain loop when it's clearer — don't force a stream. `Optional` as a return type for "maybe absent"; never as a field or parameter. Prefer composition over inheritance. Depend on `java.util.concurrent` for threading, not raw `synchronized` blocks and `wait`/`notify`.

## 2. Toolchain

Build with **Maven** (`pom.xml`) or **Gradle** (`build.gradle[.kts]`) — match the repo. Test with **JUnit 5** (Jupiter) + **AssertJ** (fluent assertions) + **Mockito** (mocks). Format with Spotless (google-java-format/Palantir); static analysis with Error Prone, SpotBugs, or Checkstyle. Verify: `mvn verify` or `./gradlew build` (both compile, test, and check). Use the Gradle/Maven wrapper (`./gradlew`, `./mvnw`) committed in the repo — don't assume a globally installed version.

## 3. Error handling

Checked exceptions must be declared or handled; unchecked (`RuntimeException`) propagate freely. Catch the specific type, and catch narrow before broad. Always preserve the cause: `throw new ServiceException("loading user", e)` — losing the original stack trace is the most common debugging self-sabotage. try-with-resources (`try (var conn = ...)`) auto-closes `AutoCloseable` in reverse order. Never catch `Throwable`/`Error` (that's OOM, stack overflow — let them kill the process). Don't use exceptions for control flow.

## 4. Footguns

- **`==` vs `.equals()`**: `==` compares references for objects. `"a" == new String("a")` is false. Use `.equals()`; `Objects.equals(a,b)` is null-safe.
- **`NullPointerException`**: the national sport. Prefer `Optional`, `Objects.requireNonNull` at boundaries, and annotations (`@Nullable`/`@NonNull`).
- **Autoboxing traps**: `Integer` caches −128..127, so `==` on boxed ints "works" then fails above 127. Unboxing a `null Integer` throws NPE.
- **Mutable static / shared state**: not thread-safe by default; a `HashMap` under concurrent writes corrupts. Use `ConcurrentHashMap`.
- **`equals` without `hashCode`**: breaks every hash collection. Override both (or use a `record`).
- **Integer overflow** is silent: `Integer.MAX_VALUE + 1` wraps negative. Use `Math.addExact` or `long`.
- **Floating point money**: use `BigDecimal` (constructed from a *String*, not a double).
- **Modifying a collection while iterating**: `ConcurrentModificationException`. Use an `Iterator.remove` or `removeIf`.
- **`Arrays.asList` is fixed-size**; `.add` throws. Wrap in `new ArrayList<>(...)`.
- **Resource leaks**: streams, connections not in try-with-resources.
- **Calling overridable methods from a constructor** runs the subclass override before the subclass is initialized.

## 5. Testing

JUnit 5: `@Test`, `@ParameterizedTest` with `@ValueSource`/`@CsvSource` for table-driven cases, `@BeforeEach`, `assertThrows` for failure paths. AssertJ's `assertThat(x).isEqualTo(...)` reads better and gives richer failures than bare asserts. Mockito for collaborators — mock the interface you own, verify interactions only when the interaction is the behavior. Testcontainers for real DB/broker integration tests instead of mocking the database. Keep unit tests fast and pure; push I/O into integration tests.

## 6. Security

Parameterize JDBC (`PreparedStatement` with `?`) — never string-concatenate SQL. Never Java-native-deserialize untrusted data (`ObjectInputStream`) — a decade of RCE lives there; use JSON with an explicit schema. Validate input (Bean Validation `@Valid`). Avoid reflection on untrusted class names. Keep secrets out of code and logs. Use vetted crypto (`javax.crypto`, BouncyCastle); never roll your own. Audit dependencies for known CVEs with OWASP Dependency-Check (`mvn dependency-check:check` or `./gradlew dependencyCheckAnalyse`).

## 7. Versions

Confirm the JDK the project targets (`pom.xml`/`build.gradle` `sourceCompatibility`, `java --version`) before using new syntax. LTS line: **8, 11, 17, 21, 25** (25 shipped Sept 2025). Milestones: **8** lambdas/streams/`Optional`; **9** modules; **10** `var`; **11** first modern LTS, HTTP client; **14–16** `record`, `switch` expressions, pattern matching for `instanceof`; **17** sealed classes; **21** virtual threads, pattern matching for `switch`, record patterns; **25** further pattern/concurrency refinements. Writing a `record` on a Java 8 target won't compile — check first. Many enterprise shops are still on 8/11; don't assume 21+.

## 8. Pre-handoff checklist

- [ ] `mvn verify` / `./gradlew build` green (compile + test + checks)
- [ ] `.equals()`/`Objects.equals` for object comparison, not `==`
- [ ] Resources in try-with-resources; no leaks
- [ ] Exceptions specific, cause preserved, nothing swallowed
- [ ] Shared state thread-safe; right concurrent collection
- [ ] No native deserialization or string-built SQL on untrusted input
- [ ] Syntax within the target JDK's feature set
