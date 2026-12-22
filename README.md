# claude-code-skills

Robert's Claude Code plugins and skills. The **fable-\*** family transfers the working discipline and language craft of **Claude Fable 5** onto weaker models (e.g. Opus 4.8) — it's context, not training, but it closes much of the quality gap: verify instead of guess, test instead of declare, finish instead of stub. Alongside them: standalone skills for precision research, token economy, and safe prompting.

Everything here is installable as a plugin from one marketplace.

---

## PL

### Co to jest

Pięć pluginów Claude Code w jednym marketplace:

| Plugin | Wersja | Co robi |
|---|---|---|
| **fable-code** | 0.6.0 | Uczy każdy model Claude pisać jak Fable 5: idiomatyczny, przetestowany, świadomy pułapek kod w **30 językach** + **15 przekrojowych plików craft** (architektura, testy, bezpieczeństwo, współbieżność, API, obserwowalność, czas, weryfikacja w działaniu, środowisko i inne). |
| **fable-plugin** (`fable-mind`) | 0.5.0 | Doktryna pracy: zrozum → zaplanuj → działaj → zweryfikuj → rozszerz; 14 playbooków domenowych (kod, research, pisanie, dane, osąd, agentic, pliki, bazy, integracje, planowanie, troubleshooting, komunikacja, proaktywność, weryfikacja). Składa się z fable-code. |
| **precision-research** | 1.2.0 | Rygor badawczy: triangulacja, datowanie źródeł, kalibrowana pewność, falsyfikacja — plus silnik odkrywania (ciągnięcie wątków, konwergencja, synteza przecięć). Inline'owy towarzysz harnessu deep-research. |
| **token-optimizer** | 1.2.0 | Ekonomia tokenów przy kodowaniu w dowolnym języku: dźwignie wejścia, wyjścia i długiej sesji/cache — ten sam efekt, dużo mniej tokenów, poprawność ponad wszystko. |
| **fable-safe-prompting** | 1.3.0 | Przepisuje legalny prompt tak, by jego intencja była jednoznaczna i rzadziej trafiał na fałszywą odmowę klasyfikatorów w modelach Fable, Opus i Sonnet. Sanityzator ku bezpieczeństwu, nie obejście. Dostarcza komendę `/fable-safe`. |

### Kompozycja

`fable-mind` niesie *proces*, `fable-code` niesie *rzemiosło językowe* — przy zadaniu kodowym fable-mind routuje do 30 playbooków językowych fable-code, a bez niego działa samodzielnie. Trzy pozostałe skille są niezależne i dokładają się przy researchu, ekonomii tokenów i bezpiecznym promptowaniu.

### Instalacja

```
/plugin marketplace add Ma8a/claude-code-skills
/plugin install fable-code@claude-code-skills
/plugin install fable-plugin@claude-code-skills
/plugin install precision-research@claude-code-skills
/plugin install token-optimizer@claude-code-skills
/plugin install fable-safe-prompting@claude-code-skills
```

(Marketplace można też dodać z lokalnej ścieżki zamiast z GitHuba.) Alternatywnie, pojedynczy skill można zainstalować ręcznie, kopiując `plugins/<nazwa>/skills/<nazwa>` do `~/.claude/skills/`.

---

## EN

### What this is

Five Claude Code plugins in one marketplace:

| Plugin | Version | What it does |
|---|---|---|
| **fable-code** | 0.6.0 | Teaches any Claude model to code like Fable 5: idiomatic, tested, footgun-aware code across **30 languages** + **15 cross-cutting craft playbooks** (architecture, testing, security, concurrency, API, observability, time, runtime verification, environment, and more). |
| **fable-plugin** (`fable-mind`) | 0.5.0 | Working doctrine: understand → plan → act → verify → extend; 14 task-domain playbooks (coding, research, writing, data, judgment, agentic, files, databases, integrations, planning, troubleshooting, communication, proactivity, verification). Composes with fable-code. |
| **precision-research** | 1.2.0 | Research rigor: triangulation, source-dating, calibrated confidence, adversarial falsification — plus a discovery engine (thread-chasing, convergence, intersection synthesis). Inline companion to a deep-research harness. |
| **token-optimizer** | 1.2.0 | Token economy for coding in any language: input, output, and long-session/caching levers — same result, far fewer tokens, correctness first. |
| **fable-safe-prompting** | 1.3.0 | Rewrites a legitimate prompt so its intent is unambiguous and less likely to draw a false-positive refusal from the classifiers in Fable, Opus, and Sonnet models. A sanitizer toward safety, not a bypass. Ships the `/fable-safe` command. |

### Composition

`fable-mind` carries the *process*; `fable-code` carries the *language craft* — on a coding task fable-mind routes to fable-code's 30 language playbooks, and works standalone without it. The other three skills are independent and contribute on research, token economy, and safe prompting.

### Install

```
/plugin marketplace add Ma8a/claude-code-skills
/plugin install fable-code@claude-code-skills
```

Then install any of the other plugins the same way. A single skill can also be installed manually by copying `plugins/<name>/skills/<name>` into `~/.claude/skills/`.

---

*A skill is context, not training. These won't give a weaker model Fable 5's raw reasoning — but they make it check instead of guess, test instead of declare done, and finish instead of leaving stubs. A real, measurable quality difference.*
