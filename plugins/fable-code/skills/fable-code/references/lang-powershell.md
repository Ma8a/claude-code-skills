# PowerShell playbook

## Golden rules

- Use approved `Verb-Noun` names (`Get-`, `Set-`, `New-`, `Remove-`). `Get-Verb` lists the sanctioned set.
- PowerShell passes **objects**, not text. Don't parse string output when you can filter and select properties.
- `Set-StrictMode -Version Latest` + `$ErrorActionPreference = 'Stop'` at the top, or errors slip past silently.
- Full cmdlet names and parameters in scripts; aliases (`?`, `%`, `gci`) are for the interactive prompt only.
- Confirm Windows PowerShell 5.1 vs PowerShell 7+ — modules and syntax differ.

## 1. Idioms and style

`PascalCase` for functions (`Verb-Noun`), `$camelCase` or `$PascalCase` for variables, full parameter names. Pipe objects between cmdlets: `Get-Process | Where-Object CPU -gt 100 | Select-Object Name, CPU`. Prefer cmdlets over external exes when one exists. Use `[CmdletBinding()]` and typed `param()` blocks for real functions, with `[Parameter(Mandatory)]` and validation attributes (`[ValidateSet(...)]`, `[ValidateNotNullOrEmpty()]`). Support the pipeline via `process { }` blocks. Output objects (`[PSCustomObject]@{...}`), don't `Write-Host` data — `Write-Host` writes to the console and can't be captured or piped.

## 2. Toolchain

Analyze with **PSScriptAnalyzer** (`Invoke-ScriptAnalyzer -Path .`) — the linter, wire it into CI. Format via its formatter or your editor's PowerShell extension. Test with **Pester** (`Invoke-Pester`) — the standard framework, `Describe`/`Context`/`It`/`Should`. Modules via `Install-Module` from the PowerShell Gallery (`Find-Module`, `Import-Module`); pin versions with `-RequiredVersion`. Discover: `Get-Command`, `Get-Help -Full`, `Get-Member` (to see an object's real properties). Verify: `Invoke-ScriptAnalyzer -Path script.ps1 && Invoke-Pester`.

## 3. Error handling

Two error kinds: **terminating** (stop execution, catchable) and **non-terminating** (write to the error stream, keep going — the default for most cmdlets). `try/catch/finally` only catches terminating errors, so set `$ErrorActionPreference = 'Stop'` or pass `-ErrorAction Stop` per cmdlet to make failures catchable. `throw` raises a terminating error. Check `$?` (last command success) and `$LASTEXITCODE` (last native exe exit code) — they're different things. `finally` for cleanup. Don't rely on `-ErrorAction SilentlyContinue` to "handle" errors — that hides them.

## 4. Footguns

- **Non-terminating errors skip `catch`**: without `-ErrorAction Stop`/`$ErrorActionPreference='Stop'`, a failing cmdlet flows past your `try/catch`.
- **`Write-Host` isn't output**: it can't be captured or piped. Use `Write-Output`/emit objects; `Write-Host` only for genuine console UI.
- **The pipeline unrolls collections**: returning an array may emit items one by one; a single-item result may not be an array. Wrap with `@(...)` when you need an array. A function's output is *everything* uncaptured, not just `return` — stray expressions pollute the return value.
- **Comparison operators are words**: `-eq -ne -gt -lt -match -like`, not `== != >`. `>` is redirection and will overwrite a file.
- **`-eq` on a collection filters** instead of returning a boolean: `$array -eq 5` returns matching elements.
- **`$null` on the left**: `if ($x -eq $null)` — Microsoft guidance is `$null -eq $x` so a collection `$x` doesn't change the semantics.
- **Automatic type coercion**: `"5" + 5` vs `5 + "5"` differ by operand order (string concat vs numeric).
- **Execution policy** blocks scripts: not a security boundary, but it stops `.ps1` from running (`-ExecutionPolicy Bypass` for CI).
- **Aliases differ across machines**: `curl`/`wget` are aliases for `Invoke-WebRequest` in Windows PowerShell but real binaries in PS7/Linux.
- **Path separators and case**: PS7 is cross-platform; don't hardcode `\` or assume case-insensitive paths off Windows.

## 5. Testing

**Pester**: `Describe 'Thing' { It 'does X' { Get-Thing | Should -Be 'x' } }`. `Should -Throw` for terminating-error paths, `-BeOfType`, `-Contain`. `Mock Get-Item { ... }` to fake cmdlets and `Should -Invoke` to assert calls. Structure code as functions in a module so Pester can import and test them in isolation. Test parameter validation, the error branch (with `-ErrorAction Stop`), and object output shape. `Invoke-Pester -CI` for machine-readable results.

## 6. Security

Never `Invoke-Expression` (`iex`) on untrusted input — it's `eval`, the top injection vector, especially the `iex (irm http://...)` pattern. Pass arguments as arrays/splatting, not concatenated command strings. Never embed plaintext credentials; use `Get-Credential`, `[SecureString]`/`PSCredential`, SecretManagement, or env — and keep them out of logs and transcripts. Validate input with parameter attributes. Execution policy is not a security control (trivially bypassed) — don't treat it as one. Be wary of downloaded scripts; check signatures. Parameterize any SQL you build.

## 7. Versions

Confirm which PowerShell: **Windows PowerShell 5.1** (built into Windows, `.NET Framework`, Windows-only, frozen — no new features) vs **PowerShell 7+** (formerly PowerShell Core, cross-platform, `.NET`, actively developed; the `pwsh` executable). Scripts and modules aren't fully interchangeable: 7+ adds `??`, `?.`, ternary `a ? b : c`, `&&`/`||` pipeline chain operators, parallel `ForEach-Object -Parallel`, and drops some Windows-only modules; some legacy Windows modules only run under 5.1 (or via the compatibility shim). Check `$PSVersionTable.PSVersion`. Don't assume `pwsh` exists on a stock Windows box (it's 5.1 by default), and don't assume 5.1-only modules exist on Linux.

## 8. Pre-handoff checklist

- [ ] `Set-StrictMode` and `$ErrorActionPreference='Stop'` (or per-cmdlet `-ErrorAction Stop`)
- [ ] Approved `Verb-Noun` names; full cmdlet/param names, no aliases in the script
- [ ] Emits objects, not `Write-Host`; return value not polluted by stray output
- [ ] `PSScriptAnalyzer` clean; Pester tests pass, including an error path
- [ ] Word comparison operators; `$null` on the left of `-eq`
- [ ] No `Invoke-Expression` on external input; credentials via SecureString/SecretManagement, not plaintext
- [ ] Targets the right edition (5.1 vs 7+); version-specific syntax guarded
