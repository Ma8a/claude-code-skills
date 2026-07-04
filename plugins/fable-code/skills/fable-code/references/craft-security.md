# Craft — security

Load for: handling input, auth, secrets, or any code a hostile party can reach. The floor, not the ceiling — a security review by a specialist is still a security review.

## The one mental model

Data from outside your process is hostile until proven otherwise: request bodies, query params, headers, cookies, file uploads, env in multi-tenant contexts, third-party API responses, and anything read from a database that a user once wrote. Trust is not transitive — "it came from our own DB" is not safe if a user put it there.

## Injection — never mix code and data

The root cause is concatenating untrusted data into a string that some interpreter then parses. Fix it by keeping data out of the code channel:

- **SQL**: parameterized queries / prepared statements, always. `WHERE id = ?` with a bound value — never `"WHERE id = " + id`. This is non-negotiable even for "internal" tools and even for integers. Identifiers (table/column names) can't be parameters — allowlist them against a fixed set.
- **OS commands**: pass an argument array to the exec API (`["git", "clone", url]`); never build a shell string. Better, avoid the shell — use a library. If you must, there is no safe way to escape arbitrary input into `sh -c`.
- **HTML**: contextual output encoding; let the templating engine escape. Never build HTML by concatenation with user data. For rich text, sanitize with a maintained allowlist library, not a regex.
- Same principle for LDAP, XPath, NoSQL query objects, and log injection.

## Validate input, encode output

- **Validate** at the boundary: type, length, range, format, allowed set. Prefer allowlists (accept known-good) over denylists (block known-bad — always incomplete).
- **Encode** for the destination at the moment of use — the same string is safe in JSON and dangerous in HTML. Validation and encoding are different jobs; do both.
- Canonicalize before checking (decode URL-encoding, normalize Unicode, resolve `..`) — a check on the un-normalized form is bypassable. Reject path traversal by resolving to an absolute path and confirming it stays under the intended root.

## Secrets

- Never hardcode secrets in source, and never commit them. Load from environment or a secrets manager. Scan diffs for keys before committing (a pre-commit secret scanner).
- Keep secrets out of logs, error messages, stack traces, analytics, and URLs (query strings get logged everywhere). Redact when echoing.
- A secret that touched a commit is compromised — rotate it, don't just `git rm`. History remembers.
- Do not build your own crypto. Use vetted libraries; use the library's authenticated-encryption default; never roll a cipher, a token format, or a signature scheme.

## Authentication and authorization

- Store passwords only as a slow salted hash (bcrypt/scrypt/argon2) — never plaintext, never fast hashes (MD5/SHA-256 alone). Verify with the library's constant-time compare.
- Check authorization on every request at the server, per object — not just "is logged in" but "may this user touch THIS record". The most common real-world hole is IDOR: `/invoice/123` returning someone else's invoice because ownership was never checked. The client hiding a button is not authorization.
- Sessions/tokens: mark cookies `HttpOnly`, `Secure`, `SameSite`; set sensible expiry; invalidate on logout and password change.

## Deserialization and parsing

- Never deserialize untrusted data with a format that can instantiate arbitrary types (Python `pickle`, Java native serialization, unsafe YAML loaders, .NET `BinaryFormatter`). Use data-only formats (JSON) with an explicit schema and construct your own objects.
- Cap sizes and depth before parsing: limit body size, nesting depth, array length, decompressed size (zip/gzip bombs). An unbounded parser is a denial-of-service.

## Dependencies and the rest

- Third-party code is attack surface. Pin versions, run an audit tool (`pip-audit`, `npm audit`, `cargo audit`, `dotnet list package --vulnerable`), and patch known CVEs. See craft-dependencies.
- Fail closed: on an auth/validation error, deny. An exception in a permission check must not fall through to "allowed".
- Keep error detail server-side; return a generic message to the user. Stack traces and SQL errors in responses are reconnaissance for an attacker.

## Checklist

- [ ] Every query parameterized; no string-built SQL or shell commands
- [ ] External input validated (allowlist) and output encoded for its destination
- [ ] No secrets in code, logs, URLs, or error text; scanned the diff
- [ ] Authorization checked per object on the server (no IDOR)
- [ ] Passwords hashed with a slow KDF; no home-grown crypto
- [ ] No untrusted deserialization; parser inputs size- and depth-capped
- [ ] Dependency audit run; errors fail closed and leak nothing
