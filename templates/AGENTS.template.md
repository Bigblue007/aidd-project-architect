# AGENTS.md — Ústava projektu a Pravidla AI vývoje (AIDD)

> **Autoritativní ústava projektu pro AI agenty (Antigravity IDE, Cursor, Claude Code, VS Code / Kilo Code, GitHub Copilot).**
> Každý AI vývojář pracující v tomto repozitáři je povinen bezpodmínečně dodržovat tato pravidla a axiomy.

---

## 1. Non-negotiables (Neměnné principy & Fail-Fast Guardrails)

1. **Fail-Fast Schémata namísto tichých polyfillů:**
   - Zákaz lepení chybějících dat operátory `||` nebo `?? ""` na doménových datech. Pokud vstup nebo AI model vrátí neplatná data, validace (např. Zod/Pydantic) musí okamžitě selhat a reportovat přesnou příčinu.
2. **Striktní typová bezpečnost (Zero "any"):**
   - Zákaz volného `any`, `as unknown as` i obcházení typů bez explicitního zdůvodnění. Všechny modely a entity musí mít přesné typy v definované vrstvě kontraktů (např. `src/types/`).
3. **Řízený a neměnný stav (Immutability & State Stores):**
   - Zákaz přímé mutace objektů ve stavových strukturách (`.push()`, `.splice()`). Veškeré změny probíhají přes čisté akce ve storech nebo reducerech.
4. **Zákaz placeholderů a nekompletního kódu:**
   - Žádné komentáře typu `// ... existing code ...`, `// TODO implement later` nebo prázdné funkce. Každá implementace musí být funkční a úplná.
5. **Soukromí a bezpečnost API klíčů:**
   - Tajné klíče, API tokeny a hesla se NIKDY nesmí ukládat do git repozitáře ani zapisovat do nekrytých logů. Používej proměnné prostředí (`.env.local`) nebo zabezpečené lokální úložiště.
6. **Výhradně relativní cesty v dokumentaci:**
   - V žádném markdownu ani konfiguraci nesmí být absolutní cesty (žádné `C:\...` ani `/home/...`). Vše musí odkazovat relativně (např. `./docs/ARCHITECTURE.md`).
7. **Laser Focus při opravách chyb:**
   - Při řešení nahlášeného bugu neprováděj nevyžádaný plošný refaktoring okolního kódu. Dělej chirurgické zásahy.
8. **AIDD Floor a `docs/CONSTRAINTS.md`:**
   - Před psaním kódu si přečti `docs/CONSTRAINTS.md`; neoslabuj jej, aby změna prošla.
   - Žádné nové `@ts-ignore`, `eslint-disable`, `# noqa`, `# type: ignore` ani `as unknown as`.
   - Žádné stuby, prázdné `catch` ani `TODO` místo implementace.
   - Žádné skipnuté nebo smazané testy bez důvodu v commitu.
   - Žádná tajemství ve zdroji; tento soubor se nesmí oslabit, aby změna prošla.
9. **Ověřování knihoven a API (Context7 MCP):**
   - Před generováním kódu využívajícího API jakékoli knihovny ověř aktuální dokumentaci přes **Context7 MCP** (nebo oficiální dokumentaci), nikoli z paměti modelu ani z `node_modules`.
   - K architektonickým rozhodnutím v `docs/adr/` uveď zdroj, verzi a datum ověření. Co nelze ověřit, označ `neověřeno`.
10. **Jazyková disciplína & Lokalizace (i18n):**
   - **Kód, identifikátory, i18n klíče, API/IPC kódy a technické logy (`logger`) vždy anglicky.** Dokumentace (`docs/`, `README.md`) a UI texty dle volby projektu (výchozí: [doplň, např. čeština]).
   - U projektů s UI platí minimálně režim **`i18n-ready`** — **zákaz hardcoded uživatelských textů** v komponentách, helperech i nativních dialozích (vše přes typované i18n klíče, doménové namespaces a CLDR plurály dle `i18n-localization-protocol`).

**Boundaries (Always / Ask first / Never):**

| Úroveň | Pravidla |
|---|---|
| Always | validovat vstupy na hranicích, escapovat výstup, používat parametrizované dotazy, testy před commitem, tajemství mimo repo |
| Ask first | změna schématu, nová závislost, změna CI, změna auth/bezpečnostního modelu, `git commit`, bump verze |
| Never | commit tajemství, `git push` bez výslovného souhlasu, automatický bump verze/tagu, editace vendor složek, mazání testů bez schválení, obcházení constraints |

---

## 2. Režimy autonomie agenta (Agent Autonomy Modes)

Agent podporuje dva standardizované režimy práce:

### A. Režim `guided` (Výchozí interaktivní režim)
- Vhodný pro architektonická rozhodnutí, nové moduly a běžnou práci.
- Agent postupuje po krocích a na klíčových křižovatkách žádá o potvrzení směru.

### B. Režim `batch_run [issues/úkoly...]` (Autonomní dávkový režim)
- Vhodný pro odbavení série připomínek, issues nebo bugfixů najednou.
- **Povinný postup:** Agent se řídí runbookem `batch-runner-protocol`:
  1. Předem sestaví **Dependency & Impact Matrix**.
  2. Před každým dalším issue povinně projde **Dynamic Re-evaluation Gate** (ověří, že změny z předchozího issue nerozbily předpoklady dalšího).
  3. Každé issue má vlastní atomický commit (`fix(#X): ...`) a okamžité spuštění testů.

### C. Dual-Agent Routing (Volitelné dělení rolí modelů)
| Kategorie úkolu | Doporučený model |
|---|---|
| Architektura, `docs/adr/`, OpenSpec (`spec_propose`), bezpečnost, code review | Silný / frontier model |
| Atomická issues (`1–3` soubory), chirurgické bugfixy, unit testy dle hotového specu | Rychlý / ekonomický model |

> **Context Hygiene (menší kontextové okno):** Načti vždy jen `AGENTS.md`, `docs/CONSTRAINTS.md`, **jeden** relevantní skill a soubory zmíněné v issue.

---

## 3. Skill Routing Table (Matice specializovaných úloh)

Než začneš analyzovat nebo upravovat kód, VŽDY zkontroluj, zda úkol nespadá pod specializovaný runbook v `.agents/skills/` (nebo `.github/skills/`):

| Typ úkolu | Primární Runbook / Skill | Cesta | Popis a klíčové zaměření |
|---|---|---|---|
| **Architektura projektu** | `<project>-aidd-architect` | `.agents/skills/<project>-aidd-architect/SKILL.md` | Celková koncepce, modulární hranice, doménové standardy |
| **Specifikace & Velké celky (OpenSpec)** | `spec-driven-protocol` | `.agents/skills/spec-driven-protocol/SKILL.md` | Návrhy modulů, schémata, Lastenheft + Pflichtenheft před psaním kódu |
| **Oprava chyb & Bugfix** | `bug-fixing-protocol` | `.agents/skills/bug-fixing-protocol/SKILL.md` | Chirurgický řez, TDD reprodukce, zákaz fallbacků `||` a `??` |
| **Dávkové řešení issues** | `batch-runner-protocol` | `.agents/skills/batch-runner-protocol/SKILL.md` | Autonomní odbavení issues, Dynamic Re-evaluation Gate |
| **Layout & Vizuální audit** | `ui-layout-guard-protocol` | `.agents/skills/ui-layout-guard-protocol/SKILL.md` | Single-Scroll-Owner, `min-w-0`, Z-index, Playwright/axe *(jen Web/WebView UI)* |
| **Lokalizace & Práce s textem** | `i18n-localization-protocol` | `.agents/skills/i18n-localization-protocol/SKILL.md` | Jazyková disciplína, doménové namespaces, CLDR plurály, Parity Guard *(projekty s UI)* |
| **Správa GitHub Issues** | `github-issues-protocol` | `.agents/skills/github-issues-protocol/SKILL.md` | Práce přes `gh` CLI / GitHub MCP bez tokenových přepadů |

---

## 4. Technologické standardy & Architektura

* **Stack:** [Doplň: např. TypeScript 5, React 19 / Vite, Tailwind CSS v4 | Electron | C++20 + CMake | Rust]
* **Runtime profil:** [Web / Server-DB | Desktop Hybrid | Native / Systems / Real-Time / CLI]
* **Linter & kvalita:** [např. `ESLint 9 --max-warnings 0` / `oxlint` / `Biome` / `Ruff` / `clang-tidy` / `clippy -D warnings`]
* **Architektonický vzor:** [Doplň: např. Modular Monolith / Feature-Sliced Design / DSP + UI]
* **Vrstvení kódu:** *(přizpůsob zvolenému Runtime profilu)*
  - `src/types/` — Datové kontrakty, Zod schémata, TypeScript interface (Single Source of Truth).
  - `src/store/` — Stavový management (Zustand / Redux Toolkit / Pinia).
  - `src/services/` — Repozitářová vrstva, API klienti, externí služby.
  - `src/components/` — UI komponenty s důslednou ochranou layoutu.
  - `src/locales/` — Typované doménové i18n slovníky, schéma balíčků a parity test *(u projektů s UI)*.
  - `src/utils/logger.ts` — In-App diagnostický logger s ring bufferem od Day 1.

---

## 5. Workflow zkratky & Release Management

Agent reaguje na tyto standardizované povely uživatele:
* `done` $\rightarrow$ Spustí validační suite (build + lint + test), aktualizuje `docs/CHANGELOG.md` (`[Unreleased]`), navrhne Conventional Commit. Pokud byl dokončen ucelený milník, **nejprve se VŽDY zeptá uživatele na vydání nové verze** dle pravidel níže.
* `checkpoint` $\rightarrow$ Rychle zaznamená aktuální stav do `docs/PROGRESS.md` bez commitu.
* `test_project` $\rightarrow$ Spustí kompletní validační suite projektu.
* `batch_run` $\rightarrow$ Spustí autonomní zpracování fronty issues dle `batch-runner-protocol`.
* `spec_propose [název]` $\rightarrow$ Vytvoří návrh specifikace (Lastenheft + schémata + tasklist) v `docs/proposals/` a čeká na schválení.
* `spec_apply [název]` $\rightarrow$ Po schválení provede exekuci schváleného návrhu dle `spec-driven-protocol`.
* `spec_archive [název]` $\rightarrow$ Začlení dokončený návrh do trvalé specifikace `docs/specs/`.

### Pravidla sémantického verzování (Release Approval Gate)
1. **Průběžná evidence:** Změny se zapisují do sekce `## [Unreleased]` v `docs/CHANGELOG.md`.
2. **Povinný dotaz před vytvořením verze:**
   - Agent **NIKDY nesmí sám bez výslovného souhlasu uživatele** bumpovat verzi v `package.json`, uzavírat blok v `CHANGELOG.md` ani vytvářet git tag.
   - Po dokončení významného milníku se agent nejprve zeptá a navrhne SemVer úroveň (MAJOR / MINOR / PATCH) a zdůvodnění.

---

## 6. Definition of Done (DoD)

Žádná úloha není považována za hotovou, dokud:
1. Build projde bez chyb (`pnpm build` / ekvivalent).
2. Linter a typecheck nehlásí žádná varování ani chyby (`pnpm lint` / `pnpm typecheck`).
3. Všechny unit a integrační testy projdou (`pnpm test`).
4. Nové datové struktury mají schéma i typový kontrakt.
5. UI komponenty nezpůsobují horizontální scroll a dodržují z-index stupnici.
6. Commit zpráva odpovídá Conventional Commits (např. `feat(scope): message` nebo `fix(#12): message`).
7. `docs/CONSTRAINTS.md` floor projde bez změn a validační suite vrací exit code 0.
8. U projektů s UI nejsou v kódu hardcoded uživatelské texty a při `multi-locale` prochází `localeParity` test.
