# VBA playbook

## Golden rules

- `Option Explicit` at the top of every module, no exceptions — without it a typo silently creates a new empty Variant and the bug hunts you for hours.
- Qualify every object reference: no implicit `ActiveSheet`/`ActiveWorkbook`, no `Select`/`Activate` in logic — slow, fragile, and one user click away from corrupting the wrong sheet.
- Move data between Excel and VBA in bulk: one `arr = rng.Value` / `rng.Value = arr` round-trip beats ten thousand cell touches by orders of magnitude.
- Every procedure that changes application state (`ScreenUpdating`, `Calculation`, `EnableEvents`) restores it on **every** exit path, including the error path.
- Know the host and bitness: Excel vs Access vs Outlook object models differ, and 64-bit Office needs `PtrSafe`/`LongPtr` declares.

## 1. Idioms and style

`PascalCase` procedures, descriptive names (`ImportMonthlyRates`, not `Macro1`); match the codebase on variable style. One variable per `Dim` with an explicit type. `Sub` for actions, `Function` for values; parameters `ByVal` unless mutation is the point (`ByRef` is the default — a silent one). `With` blocks to qualify repeated object chains. `For Each` over collections. Sheet `CodeName`s (the `(Name)` property) instead of tab-name strings — users rename tabs. Constants for magic values; class modules when state and behavior genuinely belong together. Keep UI wiring (buttons, form events) thin — real logic in standard modules taking parameters, so it's callable and testable without clicking.

## 2. Toolchain

The VBE (`Alt+F11`) plus **Rubberduck** — the open-source add-in that retrofits modern tooling: static analysis/inspections, refactorings, and a real unit-test framework; treat it as the linter. Version control: export modules to text (`.bas`/`.cls`/`.frm` — Rubberduck or a small export macro) because `.xlsm` binaries don't diff or merge. Debugging is strong: breakpoints, Step Into (`F8`), the Immediate window (`Debug.Print`, evaluate expressions), Locals and Watches. `Debug > Compile VBAProject` before every handoff — it catches what the interpreter defers. Performance toggles (`Application.ScreenUpdating = False`, `Calculation = xlCalculationManual`) wrapped in a guard that always restores.

## 3. Error handling

Structured pattern, one per public entry point: `On Error GoTo ErrHandler`, body, then `CleanExit:` (restore state, close objects) falling through from success, and `ErrHandler:` logging `Err.Number`/`Err.Description`/`Err.Source` then `Resume CleanExit`. Raise your own with `Err.Raise vbObjectError + n, , "message"`. `On Error Resume Next` is legal for exactly one guarded statement — check `Err.Number` immediately, then `On Error GoTo 0`/back to the handler; as a blanket policy it's how spreadsheets lie. Remember: an unhandled error in an event or button handler shows the user a raw dialog and leaves `ScreenUpdating` off — the restore-on-error path is not optional.

## 4. Footguns

- **`Dim a, b As Long`** declares `a` as Variant — only `b` is a Long. Every variable needs its own `As`.
- **`Integer` is 16-bit**: overflows at 32,767 (row numbers!) — use `Long` (or `LongPtr` for API handles) always.
- **Four kinds of nothing**: `Nothing` (objects — test `Is Nothing`), `Empty` (uninitialized Variant), `Null` (database/cell no-value — propagates through expressions like SQL NULL), `""`/`vbNullString`. Testing the wrong one is a classic silent bug; `IsNull`, `IsEmpty`, `Len(s) = 0` respectively.
- **Worksheet error values** (`#N/A`, `#DIV/0!`) arrive as `CVErr` Variants that blow up arithmetic and comparisons — `IsError(v)` before using cell values.
- **`.Value` vs `.Value2` vs `.Text`**: `.Value` coerces dates/currency, `.Text` is the *displayed* string (locale- and column-width-dependent — never parse it), `.Value2` is the raw number/string — prefer it for data work.
- **ByRef default**: a helper that "just reads" a parameter can mutate the caller's variable. Declare `ByVal` deliberately.
- **Implicit ActiveSheet**: unqualified `Range("A1")` means "whatever is active right now" — in a standard module that's a moving target. Qualify: `wb.Worksheets("Data").Range("A1")`.
- **Locale-dependent parsing**: `CDate("03/04/05")` and implicit string↔date coercion follow regional settings — parse with `DateSerial`/explicit formats.
- **Events firing mid-write**: `Worksheet_Change` re-triggering on your own writes recurses — `Application.EnableEvents = False` around writes, restored in the error path.
- **`/` vs `\` vs `Mod`**: `/` is floating division (Banker's-rounding surprises when coerced), `\` integer division — and `\` truncates *after* rounding its operands.
- **VBA project password is not security** — trivially bypassed; anything "hidden" in code, names, or very-hidden sheets is readable.

## 5. Testing

**Rubberduck unit tests** are real: `'@TestModule` modules, `'@TestMethod` procedures, `Assert.AreEqual`/`Assert.IsTrue`, runnable from its Test Explorer. Design for it: pure functions that take values and return values (no sheet reads inside) test cleanly; sheet I/O stays in thin wrapper procedures. Without Rubberduck, a `RunAllTests` Sub with `Debug.Assert` calls beats nothing — but Rubberduck is free; use it. Test the data edges Excel actually produces: `Null`/`Empty`, error-value cells, dates near locale boundaries, 0 and `""`, and a bulk array from an empty range (it's not an array!). Integration: a fixture workbook with known inputs, run the macro, assert the output range. Test on 64-bit Office if any `Declare` statements exist.

## 6. Security

Office macros are a top malware vector, and the platform treats them accordingly: files from the internet get Mark-of-the-Web and **macros are blocked by default** — distribute via Trusted Locations or sign the VBA project with a code-signing certificate (self-signed only survives inside one machine/org). Never store credentials in code, defined names, or hidden sheets — the file format is readable and the project password is decoration. Database access (ADO/DAO): parameterized commands (`ADODB.Command` with `Parameters`), never SQL concatenated from cell values — spreadsheet cells are untrusted input. `Shell`/`WScript.Shell` with concatenated input is command injection. Be deliberate with auto-run (`Workbook_Open`, `Auto_Open`) — surprise execution erodes the trust your signature asked for.

## 7. Versions

The language is frozen — **VBA7** (Office 2010+) was the last real revision, adding `PtrSafe`, `LongPtr`, and `#If VBA7 / Win64` conditional compilation for the 32/64-bit split; Microsoft 365 installs 64-bit by default, so any `Declare` without `PtrSafe` marks pre-2010 code needing migration. What evolves is the *host*: dynamic-array formulas spill (a `Range` read can return more than you wrote), `ListObjects`/Power Query often beat macro ETL, and Microsoft's strategic push is **Office Scripts** (TypeScript, cross-platform) and **Python in Excel** for new automation — for greenfield cross-platform work, consider them before VBA. Mac Office runs VBA with a different filesystem/API surface and no ActiveX. Check host version, bitness, and platform before shipping.

## 8. Pre-handoff checklist

- [ ] `Option Explicit` in every module; `Debug > Compile` clean; Rubberduck inspections addressed
- [ ] No `Select`/`Activate`/implicit `ActiveSheet` in logic; sheets referenced by CodeName or explicit workbook path
- [ ] Range↔array bulk transfers; `.Value2` for data; `IsError`/`IsNull` guards on cell inputs
- [ ] Error handler per entry point; application state (events/screen/calc) restored on every exit path
- [ ] `Long` not `Integer`; `ByVal` unless mutation intended; locale-safe date handling
- [ ] Parameterized ADO/DAO queries; no secrets in the project; signing/Trusted Location story documented
- [ ] 64-bit-safe `Declare`s (`PtrSafe`/`LongPtr`); tested on the host, bitness, and platform it ships to
