# fable-code

Sister plugin to **fable-plugin**. Where `fable-plugin` (`fable-mind`) carries the general *process* doctrine — understand → plan → act → verify → extend, safety gates, proactivity — `fable-code` carries **language craft only**: how to write idiomatic, tested, footgun-free code in a specific language.

Give a weaker model this plugin and it codes like Fable: native idioms, real tests, the toolchain commands that actually verify, and the traps that bite in each language.

## How it works

One skill, `fable-code`, with two routers in `SKILL.md`:

- **Language router** — task language → `references/lang-<language>.md`
- **Craft router** — kind of work → a cross-cutting `references/craft-*.md`

The model reads the language playbook **and** every matching craft file **before writing a line of code**. A multi-language task means reading multiple language files.

Progressive disclosure: `SKILL.md` stays lean; the depth lives in `references/`.

## Contents (v0.6.0)

**Languages (30):** Python, SQL, JavaScript, TypeScript, Java, Kotlin, C#, Go, Rust, C, C++, Swift, Ruby, PHP, Bash, PowerShell, Dart, Scala, Elixir, Haskell, Lua, R, Julia, Zig, Terraform (HCL), GraphQL, Groovy, Clojure, F#, VBA.

**Craft (cross-cutting, 15):** architecture, testing, debugging, security, performance, review, git, dependencies, legacy, concurrency, API design, observability, time, runtime verification, dev environment.

Each language playbook follows the same 8-part template (idioms, toolchain, error handling, footguns, testing, security, versions, pre-handoff checklist) plus a **best-practices + golden-rules** layer, so they stay comparable.

## Anti-duplication

`fable-code` does **not** repeat the process doctrine. That lives in `fable-mind`. If `fable-plugin` is installed, the two compose. If it is not, `SKILL.md` carries a 5-line emergency loop so `fable-code` still works standalone.

## Install

Drop the `.plugin` file into your Cowork/Claude Code plugin sources, or unzip into your plugins directory. The skill triggers on coding verbs (build, implement, debug, refactor, fix) in English and Polish, and on language names.

---

# fable-code (PL)

Plugin siostrzany do **fable-plugin**. Tamten (`fable-mind`) niesie ogólną doktrynę *procesu* — zrozum → zaplanuj → działaj → zweryfikuj → rozszerz, bramki bezpieczeństwa, proaktywność. Ten niesie **wyłącznie rzemiosło językowe**: jak pisać idiomatyczny, przetestowany, wolny od pułapek kod w konkretnym języku.

Daj słabszemu modelowi ten plugin, a zacznie kodować jak Fable: natywne idiomy, prawdziwe testy, komendy toolchaina które faktycznie weryfikują, i pułapki typowe dla danego języka.

## Jak działa

Jeden skill, `fable-code`, z dwoma routerami w `SKILL.md`:

- **Router językowy** — język zadania → `references/lang-<język>.md`
- **Router rzemiosła** — typ pracy → przekrojowy plik `references/craft-*.md`

Model czyta playbook językowy **oraz** pasujące pliki przekrojowe **zanim napisze linijkę kodu**. Zadanie w wielu językach = wiele plików do przeczytania.

Progressive disclosure: `SKILL.md` jest krótki; głębia siedzi w `references/`.

## Zawartość (v0.6.0)

**Języki (30):** Python, SQL, JavaScript, TypeScript, Java, Kotlin, C#, Go, Rust, C, C++, Swift, Ruby, PHP, Bash, PowerShell, Dart, Scala, Elixir, Haskell, Lua, R, Julia, Zig, Terraform (HCL), GraphQL, Groovy, Clojure, F#, VBA.

**Rzemiosło (przekrojowe, 15):** architektura, testowanie, debugowanie, bezpieczeństwo, wydajność, review, git, zależności, legacy, współbieżność, projektowanie API, obserwowalność, czas, weryfikacja w działaniu, środowisko.

Każdy playbook językowy trzyma się tego samego 8-punktowego szablonu (idiomy, toolchain, obsługa błędów, pułapki, testowanie, bezpieczeństwo, wersje, checklist przed oddaniem) plus warstwa **best practices + złote zasady**, żeby były porównywalne.

## Anty-duplikacja

`fable-code` **nie** powiela doktryny procesu. Ta żyje w `fable-mind`. Jeśli `fable-plugin` jest zainstalowany, oba się składają. Jeśli nie — `SKILL.md` niesie 5-linijkową pętlę awaryjną, więc `fable-code` działa samodzielnie.

## Odpowiadaj w języku użytkownika

Treść playbooków jest po angielsku (najlepsza zgodność modeli), ale skill ma regułę: zawsze odpowiadaj w języku użytkownika.
