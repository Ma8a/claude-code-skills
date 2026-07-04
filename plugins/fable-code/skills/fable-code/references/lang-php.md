# PHP playbook

## Golden rules

- `declare(strict_types=1);` at the top of every file — without it PHP silently coerces types and hides bugs.
- Type-hint everything: parameters, return types, properties. Modern PHP has a real type system; use it.
- Never build SQL by concatenation — prepared statements (PDO/mysqli) always; PHP powers a huge share of the web's SQL-injection CVEs.
- Handle failure as exceptions (`Throwable`), not `@`-suppression or `false`-return checks scattered everywhere.
- Confirm the PHP version and framework (Laravel / Symfony?) before using recent syntax.

## 1. Idioms and style

**PSR-12** coding style, **PSR-4** autoloading via Composer. `camelCase` methods, `PascalCase` classes, `SCREAMING_SNAKE` constants. Strict types plus full type declarations — union types, nullable `?T`, `mixed`, `never`. Constructor property promotion (`public function __construct(private Foo $foo) {}`). `readonly` properties, backed enums, named arguments, first-class callable syntax. `match` (strict comparison, no fallthrough, returns a value) over `switch`. Null-safe operator `?->`. Immutable value objects. `===` (type-strict) over `==`. Composer for every dependency and for autoloading — no hand-written `require` of library files.

## 2. Toolchain

**Composer** manages dependencies and autoloading via `composer.json`/`composer.lock` (both committed). Static analysis with **PHPStan** or **Psalm** is the single biggest quality lever in PHP — run it at a high level in CI. Format to PSR-12 with **PHP-CS-Fixer** or **PHP_CodeSniffer** (`phpcs`/`phpcbf`). Test with **PHPUnit** (dominant) or **Pest**. Verify: `composer validate && vendor/bin/phpstan && vendor/bin/phpunit`. Frameworks add their own CLIs: Laravel's `artisan`, Symfony's `console`.

## 3. Error handling

Modern PHP throws `Throwable` — `Error` for engine faults (including a `TypeError` on a type mismatch under strict types), `Exception` for application errors. `try/catch/finally`; catch specific types, or a union (`catch (TypeError|ValueError $e)`). `declare(strict_types=1)` makes type mismatches throw instead of silently coercing — a feature, keep it on. Don't suppress with `@`. Wrap legacy `false`/`null`-returning APIs into exceptions at your boundary. Custom exceptions extend the SPL hierarchy. In development, configure the app to promote warnings and notices to exceptions so they can't hide.

## 4. Footguns

- **Loose `==`**: pre-8.0, `0 == "a"` was true; 8.0 fixed the string↔number rules, but `"1" == "01"` is still true. Use `===`.
- **Type juggling**: numeric-string surprises (`"1e2" == "100"`). Strict types plus `===` defuse most of it.
- **Undefined key/property** access emits a warning and yields `null` — guard with `??`, `isset`, `array_key_exists`.
- **Arrays are list *and* map**: `array_filter` preserves keys, leaving gaps in what you thought was a list — re-index with `array_values`.
- **`empty()`/`isset()` quirks**: `empty("0")` is true; `isset($x)` is false when `$x` is `null`.
- **Floating-point money** — use integer cents or `bcmath`/`Decimal`.
- **`foreach ($items as &$value)`** leaves `$value` a dangling reference to the last element after the loop — `unset($value)` afterward, or avoid the `&`.
- **`@` suppression** hides real failures — never use it to "handle" an error.
- **`switch` uses loose comparison and falls through** — prefer `match` (strict, no fallthrough).
- **Superglobals** (`$_GET`/`$_POST`/`$_COOKIE`/`$_SERVER` headers) are untrusted input, always.

## 5. Testing

PHPUnit (`extends TestCase`; `#[Test]` attributes or `test*` methods). Use **`assertSame`** (strict) over `assertEquals` (loose) — matching the language's own `===` discipline. Data providers via `#[DataProvider]`; `expectException(...)` for failure paths. Mock at your seams with PHPUnit mocks or **Mockery**. **Pest** for a lighter syntax if the repo uses it. In Laravel/Symfony, use the framework's HTTP tests and database transaction/refresh helpers. Test the `TypeError` and exception branches. Keep unit tests off the real database; hit a test DB in integration tests.

## 6. Security

**Prepared statements** (PDO `prepare`/`execute` with bound parameters) for every query — the top PHP vulnerability. Escape output for its context: `htmlspecialchars` for HTML to prevent XSS; framework templating (Blade/Twig) auto-escapes — don't disable it for untrusted data. Validate and filter all input (`filter_var`, framework validation); treat every superglobal as hostile. Hash passwords with `password_hash`/`password_verify` (bcrypt/argon2) — never `md5`/`sha1`. CSRF tokens on state-changing requests. No `eval` and no `unserialize()` on untrusted data (object-injection RCE — use JSON). Keep secrets in env/`.env` (never committed). Run **`composer audit`** and PHPStan's security rules; set secure, `HttpOnly`, `SameSite` session cookies.

## 7. Versions

Check `php -v` and `composer.json`'s `require.php`. The **8.x** line is effectively a different language from 5.x/7.x — don't write legacy PHP. Milestones: **7.0** scalar/return types; **7.4** typed properties, arrow functions; **8.0** union types, named args, attributes, `match`, constructor promotion, JIT, saner `==`; **8.1** enums, `readonly` properties, fibers, `never`; **8.2** `readonly` classes, DNF types; **8.3** typed class constants, `#[\Override]`; **8.4** (Nov 2024) property hooks, asymmetric visibility, `new` without parentheses; **8.5** (Nov 2025) the pipe operator `|>`, a URI extension, clone-with. The current stable is **8.5** (patch 8.5.8 by mid-2026). An `enum` or `match` on a PHP 7 host is a fatal error — confirm the target.

## 8. Pre-handoff checklist

- [ ] `declare(strict_types=1)` present; parameters, returns, and properties typed
- [ ] PHPStan/Psalm clean at the project's level; PSR-12 via CS-Fixer/phpcs
- [ ] PHPUnit green; `assertSame` for equality; exception paths covered
- [ ] `===` not `==`; `match` not fallthrough `switch`; `??`/`isset` for maybe-undefined
- [ ] Every query a prepared statement; output escaped for its context
- [ ] Passwords via `password_hash`; no `eval`/`unserialize` on untrusted input; `composer audit` run
- [ ] Syntax within the target PHP (and framework) version
