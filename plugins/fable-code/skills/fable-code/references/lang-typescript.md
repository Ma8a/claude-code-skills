# TypeScript playbook

Read `lang-javascript.md` too — every JS idiom and footgun still applies. This file covers the type system on top.

## Golden rules

- Turn on `strict`. TypeScript without `strict` is JavaScript with extra syntax and false confidence.
- `any` defeats the entire point. Reach for `unknown` and narrow, never `any`.
- Types describe runtime reality — they don't enforce it. Validate external data at the boundary.
- Let inference work; annotate the boundaries (function params, return types, exported API), not every local.
- A red squiggle is a real bug more often than the compiler is wrong. Don't reflexively cast it away.

## 1. Idioms and style

Prefer `type` aliases for unions and function types, `interface` for object shapes that may be extended/merged — pick one convention per project and hold it. Model states as discriminated unions (`{ kind: 'ok', value } | { kind: 'err', error }`) and switch on the tag — this is TS's best feature. Derive, don't duplicate: `keyof`, `typeof`, indexed access, and utility types (`Partial`, `Pick`, `Omit`, `Record`, `ReturnType`). Readonly by default (`readonly` fields, `as const`). Avoid enums; prefer union-of-literals or `as const` objects. Name types in `PascalCase`.

## 2. Toolchain

`tsc` is the type checker and reference compiler; `tsconfig.json` is the control panel (`"strict": true` non-negotiable). Most builds transpile with esbuild/swc/Vite and run `tsc --noEmit` separately for checking (fast build, real check). Lint with **typescript-eslint** (enable type-aware rules for the good ones). Test with Vitest (first-class TS) or Jest + ts-jest/swc. Verify: `tsc --noEmit && npm run lint && npm test`. Type-checking is not optional CI — a green build that skipped `tsc` proves nothing.

## 3. Error handling

`catch` binds the error as `unknown` under strict — narrow it (`err instanceof Error`) before use. TS has no checked exceptions, so a function's throwing is invisible in its type; document it or model failure in the return type. A common idiom is a `Result<T, E>` union for expected failures, reserving `throw` for the truly exceptional. Type your errors; don't `catch (e: any)`.

## 4. Footguns (type-system specific)

- **`any` spreads**: one `any` silently disables checking through everything it touches. Ban it; use `unknown`.
- **Type assertions lie**: `x as Foo` tells the compiler to stop checking — it does NOT convert or validate. A wrong assertion crashes at runtime with no warning.
- **Types are erased at runtime**: no `if (x instanceof MyInterface)`. You cannot reflect on types; validate shapes with actual runtime code.
- **External data is `any`/unsafe**: `JSON.parse`, `fetch().json()`, `process.env` are typed `any`/`string|undefined` but hold *whatever actually arrived*. Types don't check it — validate with zod/valibot at the edge.
- **`as const` needed for literal inference**: otherwise `{ kind: 'ok' }` widens `kind` to `string` and breaks the union.
- **Structural typing**: an object with extra fields still matches — types are shapes, not nominal identities. Excess-property checks only fire on fresh object literals.
- **`strictNullChecks` off** hides the entire class of null bugs — confirm it's on.
- **`!` non-null assertion** silences the compiler and crashes if you're wrong. Narrow instead.
- **`Function`, `object`, `{}` types** are traps (`{}` means "anything but null/undefined"). Be specific.
- **Enum quirks**: numeric enums are bidirectional maps and allow invalid numeric values; prefer literal unions.

## 5. Testing

As JS (Vitest/Jest), with types adding value: test that runtime validators (zod schemas) accept good and reject bad payloads, since that's where types meet reality. Use `expectTypeError`/`tsd`/`expect-type` for type-level tests on tricky generic utilities. Don't test what the compiler already guarantees — test the runtime behavior and the boundary validation.

## 6. Security

Same as JS, plus: never trust types on inbound data — a `User` type on an unvalidated `req.body` is a false guarantee an attacker walks through. Validate and parse at every trust boundary. `as` casts on external input are a security smell. Keep `strict` on so null/undefined holes can't hide.

## 7. Versions

Check `typescript` version in `package.json` and the `tsconfig` `target`/`module`/`lib` before using new syntax. Milestones: `satisfies` operator, `const` type parameters, decorators (the standard ES form differs from the old experimental `experimentalDecorators` — know which the project uses), `using`/`await using` for explicit resource disposal, template-literal types. `target` controls downleveling; `module`/`moduleResolution` must match the runtime (`NodeNext` for modern Node ESM). A feature the installed compiler doesn't know is a parse error — confirm the version.

## 8. Pre-handoff checklist

- [ ] `tsc --noEmit` clean under `strict`; no new errors suppressed
- [ ] No `any`; `unknown` narrowed; no unjustified `as` or `!`
- [ ] External input validated at the boundary (not just typed)
- [ ] Discriminated unions handled exhaustively (`default: never` check)
- [ ] typescript-eslint and tests pass
- [ ] Plus the JavaScript checklist (===, awaited promises, no eval/innerHTML)
- [ ] Syntax matches the project's TS version and `tsconfig` target
