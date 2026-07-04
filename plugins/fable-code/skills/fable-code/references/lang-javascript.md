# JavaScript playbook

## Golden rules

- `===` always; `==` never (unless deliberately checking `== null` for null-or-undefined).
- `const` by default, `let` when you must reassign, `var` never.
- `await` every promise or return it. A floating promise is a silent, unhandled failure.
- Model absence deliberately: `null`, `undefined`, and missing are three states — pick one and be consistent.
- Verify the runtime (Node vs browser) and module system (ESM vs CommonJS) before using environment APIs.

## 1. Idioms and style

Modern ES: arrow functions, destructuring, spread/rest, template literals, optional chaining `?.`, nullish coalescing `??`, default params. Prefer immutable transforms — `map`/`filter`/`reduce`, spread to copy — over in-place mutation. Named exports over a giant default export. Async/await over raw `.then()` chains. Early return over nested `if`. Use `for...of` over arrays, `Object.entries` over `for...in` (which walks the prototype chain). `Array.isArray`, not `typeof`. Let Prettier own formatting; don't argue semicolons by hand.

## 2. Toolchain

Package manager: npm, **pnpm** (fast, strict, disk-efficient), or yarn — use whichever the repo's lockfile declares (`package-lock.json`/`pnpm-lock.yaml`/`yarn.lock`); commit it. Lint with **ESLint**; format with **Prettier** — or **Biome**, which does both fast in one binary. Test with **Vitest** (modern, ESM-native) or **Jest**. Bundle with Vite/esbuild/Rollup where needed. Scripts live in `package.json`. One-line verify: `npm run lint && npm test`. Prefer `npm ci` (lockfile-exact) in CI over `npm install`.

## 3. Error handling

`throw new Error("message")` — throw `Error` objects, never strings (you lose the stack). `try/catch` around `await`; for parallel work, `Promise.allSettled` when you need every result, `Promise.all` when any failure should abort. Attach context by wrapping: `throw new Error("loading user", { cause: err })`. Never leave an async function's rejection unhandled — it crashes Node on newer versions. Don't `catch` and swallow; at minimum log and re-throw.

## 4. Footguns

- **`==` coercion**: `0 == ''`, `0 == '0'`, `'' == '0'` all wildly inconsistent. Use `===`.
- **`this` binding**: a plain function's `this` depends on call site; a method passed as a callback loses `this`. Use arrow functions or `.bind`.
- **Floating-point money**: `0.1 + 0.2 !== 0.3`. Use integer cents or a decimal library.
- **`typeof null === 'object'`** — a historical bug; test `x === null` explicitly.
- **Mutating shared references**: objects/arrays are by-reference; a shallow copy (`{...o}`) doesn't copy nested. Use `structuredClone` for deep.
- **`sort()` is lexicographic**: `[10,9,1].sort()` → `[1,10,9]`. Pass a comparator.
- **`forEach` ignores `await`**: it doesn't wait. Use `for...of` with `await`, or `Promise.all(map(...))`.
- **`NaN !== NaN`**: test with `Number.isNaN`.
- **Falsy traps**: `0`, `''`, `NaN`, `null`, `undefined`, `false` are falsy — `if (count)` misfires on `0`. Use `??` / explicit checks.
- **Hoisting / TDZ**: `var` hoists as `undefined`; `let`/`const` throw if used before declaration.
- **Array holes and `length`**: setting `arr.length` truncates; sparse arrays behave oddly in iteration.
- **Integer limits**: beyond `Number.MAX_SAFE_INTEGER` precision silently breaks; use `BigInt`.

## 5. Testing

Vitest/Jest: `describe`/`it`/`expect`. `test.each` for table-driven cases. Mock modules with `vi.mock`/`jest.mock` at your seam; fake timers for time-dependent code (`vi.useFakeTimers`). Test async by returning/awaiting the promise and asserting on resolution AND rejection. Prefer testing behavior through the public interface; avoid asserting on internal call counts unless the call IS the behavior. For DOM, use Testing Library (query by role/text, not by test-id everywhere).

## 6. Security

Never `eval`, `new Function`, or `innerHTML` with untrusted data — that's XSS. Use `textContent` or a sanitizer (DOMPurify) for user HTML. Validate/escape all input at the boundary (zod/valibot). No secrets in client bundles — anything shipped to the browser is public. Parameterize DB queries server-side. Beware prototype pollution: merging untrusted JSON that sets `__proto__`. Set a Content-Security-Policy. `npm audit` and patch. Avoid `child_process` with shell interpolation.

## 7. Versions

Confirm the **runtime** and **module system** before coding. ESM (`import`/`export`, `"type": "module"`) vs CommonJS (`require`/`module.exports`) is the biggest split — mixing them causes the classic `Cannot use import statement`/`require is not defined` errors; check `package.json` `"type"` and file extension (`.mjs`/`.cjs`). Node vs browser: `fs`, `process`, `Buffer` are Node-only; `window`, `document`, `localStorage` are browser-only. Node LTS as of 2026 is the 24 line (22 in maintenance, 26 current); `fetch`, top-level await, and the built-in test runner are available on current Node — verify the project's minimum before relying on them. Check `package.json` `engines`.

## 8. Pre-handoff checklist

- [ ] ESLint/Biome and Prettier clean
- [ ] `===` throughout; no accidental `==`
- [ ] Every promise awaited or returned; rejections handled
- [ ] Vitest/Jest run; async success AND failure paths covered
- [ ] `const`/`let` only; no `var`; no leftover `console.log`
- [ ] No `eval`/`innerHTML`/secrets on untrusted or client-side data
- [ ] ESM/CommonJS and runtime APIs match the target environment
