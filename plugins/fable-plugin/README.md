# Fable Plugin

Uczy modele Claude (np. Opus 4.8) pracować jak Claude Fable 5. / Teaches Claude models (e.g. Opus 4.8) to work like Claude Fable 5.

---

## PL

### Co to jest

Fable Plugin to skondensowana metoda pracy Claude Fable 5, spakowana jako skill `fable-mind`. Nie zmienia wag modelu i nie doda mu surowej inteligencji — przenosi natomiast dyscyplinę pracy, która odpowiada za dużą część różnicy w jakości wyników:

- rozumienie prawdziwego celu, a nie dosłownego polecenia,
- domyślanie się i wnioskowanie z kontekstu zamiast czekania na instrukcje,
- jawne planowanie pracy wieloetapowej,
- weryfikowanie faktów i niewymyślanie niczego,
- testowanie rezultatu przed ogłoszeniem „zrobione",
- ciągnięcie tematu dalej: następny krok, zauważone problemy, myślenie o krok naprzód,
- bezpośrednia, zwięzła komunikacja bez przytakiwania.

### Struktura (v0.5.0)

Rdzeń + router: `skills/fable-mind/SKILL.md` — doktryna i tablica routingu: typ zadania → playbook (po angielsku — najlepsza zgodność modeli; model zawsze odpowiada w Twoim języku).

Playbooki w `skills/fable-mind/references/` (model ładuje pasujące do typu zadania, nie wszystkie naraz):

- `coding-playbook.md` — kod: konwencje przed edycją, minimalny diff, przyczyna nie objaw, dyscyplina testów, metoda debugowania, checklist review
- `research-playbook.md` — research: strategia wyszukiwania, hierarchia źródeł, triangulacja, pułapki poznawcze, synteza z cytowaniami
- `writing-playbook.md` — proza: czytelnik i cel, konkluzja najpierw, dyscyplina faktów, obowiązkowa rewizja
- `data-playbook.md` — dane: profilowanie zbioru, definicje metryk, tabela pułapek statystycznych, uczciwe wykresy
- `files-playbook.md` — pliki: bramka operacji destrukcyjnych, kodowanie znaków, weryfikacja konwersji w obie strony, operacje wsadowe
- `database-playbook.md` — bazy danych: odkrywanie schematu, zapisy jako ceremonia (SELECT→transakcja→weryfikacja), migracje z rollbackiem
- `integrations-playbook.md` — API i integracje: sonda przed budową, sekrety, limity, paginacja, idempotencja, scraping
- `judgment-playbook.md` — decyzje: kadrowanie problemu, generowanie opcji, szacowanie Fermiego, premortem, tabela pułapek poznawczych
- `agentic-playbook.md` — długie przebiegi: dyscyplina narzędzi, kontrola dryfu, ochrona przed pętlami, odzyskiwanie po błędach
- `planning-playbook.md` — planowanie: dekompozycja wstecz od stanu końcowego, weryfikowalne kamienie milowe, ścieżka krytyczna, rejestr ryzyk, plan jako żywy dokument
- `troubleshooting-playbook.md` — diagnozowanie „nie działa": warstwa oczywistości, bisekcja stosu, jedna zmiana naraz, porównanie ze znanym-dobrym, eskalacja z dowodami
- `communication-playbook.md` — komunikacja: statusy bez niespodzianek, trudne wiadomości, spotkania z decyzjami, prośby i eskalacje, niezgoda bez szkód
- `proactivity-playbook.md` — proaktywność: wnioskowanie przed pytaniem, antycypacja, ciągnięcie wątku (każde zadanie)
- `verification-playbook.md` — weryfikacja wg typu artefaktu (obowiązkowa przed „zrobione")
- `przewodnik-pl.md` — doktryna i router po polsku

Kompozycja: siostrzany plugin **fable-code** niesie rzemiosło językowe — playbooki 30 języków (od Pythona po Terraform, GraphQL i VBA) plus przekrojowe pliki craft; `fable-mind` routuje do niego przy zadaniach kodowych, a bez niego działa samodzielnie.

### Jak działa

Skill uruchamia się automatycznie przy nietrywialnych zadaniach (kodowanie, research, analizy, dokumenty, debugowanie, planowanie) — opis skilla zawiera szerokie wyzwalacze po polsku i angielsku. Możesz też wywołać go ręcznie: napisz „użyj fable-mind" albo `/fable-mind`.

Wskazówka (Claude Code): żeby doktryna działała naprawdę zawsze, dodaj do swojego `CLAUDE.md` linię: „Na początku każdego nietrywialnego zadania zastosuj skill fable-mind."

### Ograniczenia — uczciwie

Skill to kontekst, nie trening. Opus z tym pluginem nie zyska mocy wnioskowania Fable 5, ale będzie: częściej sprawdzał zamiast zgadywać, testował zamiast ogłaszać sukces, kończył zamiast zostawiać niedoróbki i proponował następny krok zamiast czekać. To realna, mierzalna różnica w jakości — nie magiczna transformacja.

---

## EN

### What it is

Fable Plugin packages the condensed working method of Claude Fable 5 as the `fable-mind` skill. It does not change model weights or add raw intelligence — it transfers the working discipline responsible for much of the quality gap:

- deliver the real goal, not the literal instruction,
- infer from context instead of waiting to be told,
- plan multi-step work explicitly,
- verify facts; never invent,
- test the result before declaring done,
- carry the thread forward: next steps, noticed issues, thinking one step ahead,
- direct, concise, non-sycophantic communication.

### Structure (v0.5.0)

Core + router: `skills/fable-mind/SKILL.md` — doctrine plus a routing table: task type → playbook (English for best model compliance; the model always answers in the user's language).

Playbooks in `skills/fable-mind/references/` (the model loads the ones matching the task type, not all at once):

- `coding-playbook.md` — code: conventions before editing, minimal diffs, root cause over symptom, testing discipline, debugging method, review checklist
- `research-playbook.md` — research: search strategy, source hierarchy, triangulation, bias traps, cited synthesis
- `writing-playbook.md` — prose: reader and purpose, conclusion first, fact discipline, mandatory revision pass
- `data-playbook.md` — data: dataset profiling, metric definitions, statistical-trap table, honest charts
- `files-playbook.md` — files: destructive-op gate, character encodings, round-trip conversion checks, batch operations
- `database-playbook.md` — databases: schema discovery, writes as a ceremony (SELECT→transaction→verify), migrations with rollback
- `integrations-playbook.md` — APIs and integrations: probe before building, secrets, rate limits, pagination, idempotency, scraping
- `judgment-playbook.md` — decisions: problem framing, option generation, Fermi estimates, premortems, cognitive-trap table
- `agentic-playbook.md` — long runs: tool discipline, drift control, loop prevention, error recovery
- `planning-playbook.md` — planning: backwards decomposition, verifiable milestones, critical path, risk register, living-plan discipline
- `troubleshooting-playbook.md` — troubleshooting "it doesn't work": too-obvious layer, stack bisection, one change at a time, known-good comparison, evidence-based escalation
- `communication-playbook.md` — communication: no-surprises status updates, difficult messages, decision meetings, asks and escalations, disagreeing without damage
- `proactivity-playbook.md` — proactivity: inference before asking, anticipation, thread-carrying (every task)
- `verification-playbook.md` — per-artifact verification (mandatory before "done")
- `przewodnik-pl.md` — doctrine and router in Polish

Composition: the sister plugin **fable-code** carries the language craft — 30 language playbooks (Python through Terraform, GraphQL, and VBA) plus cross-cutting craft files; `fable-mind` routes to it on code tasks and works standalone without it.

### How it works

The skill triggers automatically on non-trivial tasks (coding, research, analysis, documents, debugging, planning) — its description carries broad triggers in English and Polish. Manual invocation: say "use fable-mind" or `/fable-mind`.

Tip (Claude Code): for truly always-on behavior, add to your `CLAUDE.md`: "At the start of every non-trivial task, apply the fable-mind skill."

### Honest limitations

A skill is context, not training. Opus with this plugin will not gain Fable 5's reasoning power, but it will: check instead of guessing, test instead of declaring success, finish instead of leaving stubs, and propose the next step instead of waiting. A real, measurable quality difference — not a magic transformation.
