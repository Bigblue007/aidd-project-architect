---
name: aidd-project-architect
description: >-
  Bootstrap, scaffold, and architect modern software projects optimized from day one for AI-driven development (AIDD / Vibecoding).
  Supports Web/Server-DB, Desktop Hybrid (Electron/Tauri), and Native/Systems/Real-Time/CLI (C++/Rust/Go) profiles with AGENTS.md constitution,
  modular skills routing, i18n-ready localization, fail-fast guardrails, automated quality gates, and verified initial commit.
---

# AI Project Architect (AIDD v1.3 — Leden 2027)

Tento autoritativní skill slouží k zakládání, scaffoldingu a architektuře nových softwarových projektů, které jsou od prvního řádku kódu navržené pro spolehlivý, transparentní a vysoce efektivní vývoj ve spolupráci s moderními AI agenty (**Google Antigravity IDE**, **Cursor**, **Claude Code**, **VS Code / Kilo Code**, **GitHub Copilot**).

Vychází z produkčních zkušeností z vývoje systémů **ChronicleForge-2D**, **StoryForge (`v0.9.0`)** a **Harmonia Desktop (`v0.7.2`)**.

---

## 1. Filozofie moderního AIDD (Prosinec 2026 Standard)

Tradiční přístup k AI vývoji (jeden monolitický instrukční soubor nebo chaotické chatování) selhává ihned po překročení několika tisíc řádků kódu. Architektura AIDD v1.2 staví na 8 pevných pilířích:

1. **Ústava projektu (`AGENTS.md`) jako Single Source of Truth:**
   - Centrální kotva obsahující striktní *Non-negotiables*, technologické standardy, sémantiku verzování a *Skill Routing tabulku*.
   - Ostatní nástroje (`CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`, `.kilorules`) obsahují pouze tenké ukazatele odkazující přímo na `AGENTS.md`.
2. **Modulární dovednosti (Skills / Progressive Disclosure):**
   - Specializovaná pravidla (chirurgický bugfix, batch runner, ochrana UI layoutu, správa issues, specifikace) jsou uložena v samostatných runboocích (`.agents/skills/` nebo `.github/skills/`). Nezaplňují zbytečně kontextové okno modelu a aktivují se přesně podle typu úkolu.
3. **Fail-Fast & Anti-Rationalization Guardrails:**
   - Zákaz tichých runtime fallbacků (`||`, `??`) na doménových datech.
   - Zákaz obcházení typů (`any`, nepodložené přetypování).
   - Zákaz placeholderů a nekompletního kódu (`// ... existing code ...`, `// TODO`).
   - Zákaz nekrytých API klíčů v repozitáři nebo v nezabezpečených logách.
4. **Dvouúrovňová autonomie agenta (`guided` vs. `batch_run`):**
   - Podpora jak interaktivního vedení krok za krokem (`guided`), tak plně autonomního dávkového odbavování fronty úkolů (`batch_run [issues...]`).
   - V dávkovém režimu je agent chráněn mechanismem **Dynamic Re-evaluation Gate**, který po každém vyřešeném issue re-evaluuje stav repozitáře a chrání předchozí řešení před nechtěnou regresí.
5. **Reprodukovatelné prostředí dle Runtime profilu:**
   - Web / Server-DB: Docker Compose se souborovým pollingem (`CHOKIDAR_USEPOLLING=true`, `usePolling: true`), striktní loopback bind (`127.0.0.1:<port>`) a limity CPU/paměti.
   - Desktop Hybrid a Native/Systems/CLI: bez Dockeru — nativní build/packaging s bezpečnostní baseline (OS keychain, IPC guard, compiler warnings-as-errors).
6. **Vizuální ochrana layoutu (UI Layout Guard):**
   - Striktní uzavření viewportu (`h-screen overflow-hidden`), prevence přetečení flexboxu (`min-w-0`), standardizovaná sémantická stupnice vrstev (Z-Index 0–60), runtime In-App Layout Guardian a headless ověřování bounding boxů.
7. **In-App Diagnostika & Logger od Day 1:**
   - Integrovaný in-memory ring buffer (500 záznamů v RAM) s automatickou cenzurou API klíčů a tokenů a 1-click Markdown reportem optimalizovaným pro předání AI agentovi.
8. **Spec-Driven Development (OpenSpec Standard) pro velké celky:**
   - Specifikace je modrotisk; kód je pouhý downstream artefakt. Agilní spojení **Lastenheftu** (požadavků, hodnoty a hranic) a **Pflichtenheftu** (technických Zod schémat a kontrolních bodů) před napsáním kódu. Lze aktivovat od Day 1 nebo kdykoliv později, jakmile projekt roste do komplexity.

---

## 2. Kontext prostředí & Výchozí předpoklady

Při inicializaci vždy respektuj:
- **Dual-boot a Multiplatformní integrita:** Windows 11 / Linux (Pop!_OS/Ubuntu/macOS) $\rightarrow$ textové soubory musí mít vynuceno `eol=lf` přes `.gitattributes` a skripty spustitelné na obou platformách.
- **Hardware ohleduplnost:** Vývojářský stroj často provozuje lokální LLM, Antigravity/Cursor a kontejnery současně. Kontejnery a buildy musí respektovat alokační stropy (výchozí limit: max 2 GB RAM a 2 CPU na dev službu).
- **Tooling & MCP Integrace:**
  - Využívej globální MCP server `context7` k ověřování aktuálních verzí frameworků (React, Vite, Next.js, Tailwind v4, Zod, Vitest atd.).
  - Pro práci s GitHub Issues a repozitářem preferuj oficiální `gh` CLI.
  - V Antigravity IDE respektuj pravidla sandboxu (pnpm instalace prováděj dle potřeby, buildy a testy sandboxovaně).
  - Rozhodnutí o API/knihovně ověř v oficiální dokumentaci (context7 nebo oficiální docs), ne z paměti modelu.
  - Ulož zdroj a verzi (odkaz + datum) k rozhodnutí nebo do ADR.
  - Co nelze ověřit, označ `neověřeno` a nestavěj na tom bez potvrzení.
- **Výhradně relativní cesty:** Žádné absolutní cesty (`file:///C:/...` nebo `D:\...`) v dokumentaci ani v konfiguracích. Vše musí být přenositelné.
- **Žádný push ani bump verze bez povolení:** Zákaz spouštění `git push` a zákaz vytváření nové verze v `package.json` / git tagu bez výslovného souhlasu uživatele.

---

## 3. Fázový postup inicializace projektu

```mermaid
flowchart TD
    F1[Fáze 1: Doména, Strategie & Stack] --> F2[Fáze 2: Git Repo, Cross-Platform & CI Pipeline]
    F2 --> F3[Fáze 3: AI Ústava & Governance AGENTS.md]
    F3 --> F4[Fáze 4: Modulární Runbooky & Guardrails]
    F4 --> F5[Fáze 5: Kontejnerizace, DX & In-App Logger]
    F5 --> F6[Fáze 6: Validace, Layout Audit & Initial Commit]
```

### 3.1 Stop-Turn Gates
| Gate | Kdy | Povinný výstup | Agent musí |
|---|---|---|---|
| G1 Intent | po Fázi 1 | potvrzený restate | ukončit turn, čekat na „ano“ |
| G2 Spec/Proposal | po návrhu specu | uložený dokument + open questions | ukončit turn, čekat na schválení |
| G3 Fáze | po každé fázi | splněná exit criteria | zastavit před další fází |
| G4 Release | před commitem/verzí | splněné DoD + release readiness | čekat na explicitní pokyn |

**Pravidlo:** schválení v předchozím turnu neopravňuje k automatickému pokračování do další fáze, pokud to uživatel výslovně nepožádal (výjimka: `batch_run` dle svého protokolu).

### 3.2 Verification Matrix

| Fáze | Artefakt | Důkaz |
|---|---|---|
| 1 | potvrzený intent / spec | explicitní „ano“ v novém turnu |
| 2 | repo + CI | `git status` čistý, CI workflow existuje |
| 3 | AGENTS, CONSTRAINTS, ADR | soubory existují, odkazy relativní |
| 4 | protokoly + šablony | routing tabulka sedí na soubory |
| 5 | prostředí (profil) + logger | prostředí/build dle profilu funguje, logger exportuje report |
| 6 | build/lint/test | exit code 0, žádné warningy |

**Pravidlo:** „hotovo“ bez důkazu není hotovo.

---

### Fáze 1: Doména, Strategie, Tech Stack a Režim Autonomie

1. **Strukturované zjištění požadavků uživatele:**
   - **Runtime profil:** zvol jeden ze 3 profilů (řídí Fáze 2, 4, 5 a 6):
     1. **Web / Server-DB** — webová aplikace, API, databáze v Dockeru.
     2. **Desktop Hybrid** — Electron / Tauri (bez Dockeru, OS keychain, IPC, packaging).
     3. **Native / Systems / Real-Time / CLI** — C++ / Rust / Go (VST/DSP, herní enginy, nativní nástroje, bez Dockeru).
   - **Požadavky na rozhraní:** Web/CSS/WebView UI (dashboard, editor, web se scrollem), čistě nativní GUI, nebo bez UI.
   - **Lokalizace & jazyková disciplína (i18n):**
     - Pro každý projekt s UI je výchozí režim **`i18n-ready`** (start v 1 jazyce přes typované klíče a doménové namespaces, žádné hardcoded UI texty — režim „bez i18n“ je pro UI zakázán) nebo **`multi-locale`** (2+ jazyky od Day 1, např. `cs` + `en`, vč. parity testu). Pouze čistě headless CLI/DSP projekty bez UI vrstvu i18n přeskočí.
     - Vždy platí jazykové rozdělení: **kód, identifikátory, i18n klíče a technické logy vždy anglicky**; UI texty (přes slovníky) a dokumentace dle projektu (obvykle česky).
   - **Technologické preference:** Preferovaný jazyk (TypeScript, Python, Rust, C++, Go), framework (React, Next.js, Fastify, FastAPI, JUCE/iPlug2), styling (Tailwind CSS v4).
   - **Autonomie vývoje:** Přednostní režim spolupráce (`guided` pro těsnou konzultaci vs. `batch_run` pro rychlé odbavování dávek).
   - **Specifikace vs. Issues (OpenSpec):** Zda projekt začíná se Spec-Driven workflow (`docs/specs/` a `docs/proposals/`) pro komplexní domény, nebo čistě přes GitHub Issues (s tím, že OpenSpec lze kdykoliv aktivovat později při škálování).
2. **Ověření stacku přes `context7`:**
   - Zkontroluj aktuální stabilní verze a best practices zvolených knihoven.
3. **Předložení návrhu architektury ke schválení:**
   - Runtime, bundler a hlavní knihovny.
   - Typové schéma (např. Zod pro TypeScript, Pydantic pro Python).
   - Testovací framework (Vitest, Playwright, Pytest) a linter (ESLint + Biome / Ruff).
4. **Intent gate — nejdřív kontext, potom jedna otázka:**
   - Projdi repo a kontext, teprve pak se ptej. Napiš `HYPOTÉZA`, `JISTOTA: ~xx % — chybí: …`, jednu `OTÁZKU` a `ODHAD`.
   - Ptej se po jedné otázce, max 5–7 kol; při třech kolech bez růstu jistoty se vrať k reframingu. Při „whatever you think“ nabídni dvě konkrétní možnosti, nepřebírej rozhodnutí.
   - Výstup: krátký restate `Výsledek / Uživatel / Proč teď / Úspěch / Omezení / Mimo rozsah`; explicitní „ano“ je podmínka pokračování.
5. **Práh pro spec:** Mini-spec (nebo OpenSpec proposal) je povinný při > 3 souborech, odhadu > 2 hodin agentní práce, více než jednom modulu / veřejném rozhraní, nové závislosti, migraci schématu nebo změně CI. Pro jednosouborovou opravu stačí Issue nebo krátký task.
6. **Dependency discipline:** Preferuj existující stack před novou knihovnou. Před přidáním ověř velikost, licenci, poslední commit, známé zranitelnosti a alternativu ve standardní knihovně. Jedna závislost na změnu; u bumpu čti changelog a reviewuj lockfile diff. Žádné hromadné „bump dependencies“ commity.

---

### Fáze 2: Git Repozitář, Cross-Platform Interoperabilita & CI/CD Pipeline

1. **Inicializace repozitáře:** `git init` (pokud již není inicializován).
2. **Instalace `.gitattributes`:**
   - Zkopíruj šablonu z `templates/gitattributes.template`.
   - Vynucuje `eol=lf` pro veškeré textové soubory a deklaruje binární formáty.
3. **Instalace `.gitignore`:**
   - Šitý na míru zvolenému stacku (`node_modules/`, `dist/`, `.env.local`, `.venv/`, `target/`), OS artefaktům (`Thumbs.db`, `.DS_Store`) a AI editorům (`.agents/`, `.cursor/`, `.kilo/` lokální cache).
4. **Instalace GitHub Actions CI/CD Pipeline od Day 1 (`.github/workflows/ci.yml`):**
   - Zkopíruj a adaptuj šablonu z `templates/ci.template.yml`.
   - Pipeline běží na `ubuntu-latest`, spouští se na `push` a `pull_request` na hlavní větve.
   - Zahrnuje kroky: `checkout`, instalace s cache a frozen lockfile, `lint`, `typecheck`, `test`, `build`.
   - Concurrency zámek zabraňuje plýtvání CI minutami při rychlých pushích (`cancel-in-progress: true`).
5. **Volitelné propojení s GitHubem:**
   - Pokud uživatel požaduje, vytvoř repozitář přes `gh repo create` (s volbou `private` / `public`).

---

### Fáze 3: AI Governance & Ústava projektu (The Constitution)

1. **Instalace `AGENTS.md` (Ústava projektu):**
   - Zkopíruj a vyplň šablonu z `templates/AGENTS.template.md`.
   - Vyplň zvolený stack, architektonický vzor a rozvržení složek.
   - Definuj Non-negotiables (Fail-fast, zero "any", zákaz neřízených mutací, relativní odkazy, ochrana API klíčů).
   - Nastav Skill Routing Table a definice režimů `guided` a `batch_run`.
   - Zakotvi Release Approval Gate (zákaz automatického bumpu verzí a tagů bez výslovného souhlasu uživatele).
2. **Propojení editorů (Thin Pointers):**
   - Vytvoř lehká propojení odkazující na `AGENTS.md`:
     - `CLAUDE.md`: `See ./AGENTS.md for all project instructions, rules, and architecture guidelines.`
     - `.cursorrules`: `See ./AGENTS.md for authoritative coding rules and project constitution.`
     - `.github/copilot-instructions.md`: `Follow all rules and architecture defined in ./AGENTS.md.`
     - `.kilorules`: `Refer to ./AGENTS.md for project standards.`
3. **Příprava dokumentačního stromu `docs/`:**
   - `docs/ARCHITECTURE.md` — Návrh toků dat, modulárních rozhraní a diagramů.
   - `docs/CHANGELOG.md` — Založen se sekcí `## [Unreleased]`.
   - `docs/PROGRESS.md` — Pro sledování kontextu a checkpointů napříč sezeními.
   - Volitelně: `docs/specs/README.md` (index živých specifikací při aktivaci OpenSpec), `docs/i18n.md` (při `multi-locale`) a `docs/audit/` + `docs/ROADMAP.md` pro údržbu po bootstrapu.
4. **Zapsaná kvalitní laťka (`docs/CONSTRAINTS.md`):**
   - Vygeneruj `docs/CONSTRAINTS.md` z `templates/constraints.template.md` a odkaž na něj z `AGENTS.md`.
   - Pro JS/TS projekty nainstaluj spustitelný Floor Guard (`templates/check-constraints-floor.template.mjs` → `scripts/check-constraints-floor.mjs`); v C++/Rust/Python tutéž roli plní nativní flagy kompilátoru a linteru.
   - Do ústavy přidej: „Před psaním kódu si přečti `docs/CONSTRAINTS.md`; neoslabuj jej, aby změna prošla.“
5. **Architektonická paměť (ADR):**
   - Pro nezvratná nebo drahá rozhodnutí (databáze, auth, storage, AI provider, veřejné rozhraní, platební model) založ `docs/adr/NNNN-kratky-nazev.md` z `templates/adr.template.md`.
   - U malých projektů stačí jedna stránka v `docs/ARCHITECTURE.md`; ADR je doplněk, ne povinný strom.

---

### Fáze 4: Modulární Skills & Guardrails (Runbooks)

Nainstaluj sadu specializovaných runbooků do `.agents/skills/` (nebo `.github/skills/` dle preferencí týmu):

1. **`bug-fixing-protocol`:**
   - Ze šablony `templates/bug-fixing-protocol.template.md`.
   - Princip chirurgického řezu, Laser Focus, zákaz tichých polyfillů `||` a `??`, TDD test před opravou, povinná Definition of Done.
2. **`batch-runner-protocol`:**
   - Ze šablony `templates/batch-runner-protocol.template.md`.
   - Řídí autonomní režim odbavování více úkolů (`batch_run`).
   - Sestavení Dependency & Impact Matrix předem, povinný **Dynamic Re-evaluation Gate** před každým krokem a atomické commity per issue.
3. **`ui-layout-guard-protocol` (pouze pro Web / CSS / WebView UI; u čistě nativního GUI nebo CLI přeskočit):**
   - Ze šablony `templates/ui-layout-guard-protocol.template.md`.
   - Strict Viewport Containment, Single-Scroll-Owner, flexbox `min-w-0`, Z-Index stupnice (0–60), `devLayoutGuardian` a automatizovaný Playwright + `@axe-core/playwright` audit.
4. **`i18n-localization-protocol` (všechny projekty s UI — `i18n-ready` / `multi-locale`; u čistě headless CLI/DSP bez UI přeskočit):**
   - Ze šablony `templates/i18n-localization-protocol.template.md`.
   - Jazyková disciplína (anglický kód/klíče/logy, UI přes i18n), doménové namespaces, CLDR pluralizace, hranice procesů a Parity Guard.
5. **`github-issues-protocol`:**
   - Ze šablony `templates/github-issues-protocol.template.md`.
   - Správa chyb, čtení, zakládání a komentování issues přes `gh` CLI bez tokenových přepadů.
6. **`spec-driven-protocol` (OpenSpec Standard):**
   - Ze šablony `templates/spec-driven-protocol.template.md` a `templates/proposal.template.md`.
   - Řídí životní cyklus velkých funkcí (`spec_propose` $\rightarrow$ `spec_apply` $\rightarrow$ `spec_archive`), přípravu mini-Lastenheftu a technických Zod schémat před psaním kódu.
7. **Projektový Master Architect skill (`<project>-aidd-architect`):**
   - Specializovaný autoritativní skill šitý na míru doméně projektu (např. real-time audio zero-allocation hot path, DSP, DB migrace, kánon příběhu).

---

### Fáze 5: Prostředí dle Runtime profilu, DX & In-App Diagnostika

1. **Nastavení prostředí podle profilu zvoleného ve Fázi 1:**

| Profil | Prostředí & Bezpečnostní baseline |
|---|---|
| **1. Web / Server-DB** | Multi-stage `Dockerfile` + `docker-compose.yml` (`templates/docker-compose.template.yml`): polling pro Windows Docker Desktop (`CHOKIDAR_USEPOLLING=true`, `WATCHPACK_POLLING=true`), loopback `127.0.0.1:<port>`, limity (`memory: 2048M`, `cpus: '2.0'`), bind-mount + anonymní `/app/node_modules`. `user:` a read-only FS jen pro prod target; digest/tag připni u DB. Volitelně kontrola běžících portů (`127.0.0.1`, nikdy `0.0.0.0`). |
| **2. Desktop Hybrid** (Electron / Tauri) | Bez Dockeru. **Desktop Security Baseline:** tajemství výhradně v OS keychainu (`safeStorage` / `keyring`), ne v rendereru/`localStorage`; IPC validace povoleného podadresáře proti Path Traversal; `sandbox: true`, `will-navigate` guard, `Content-Security-Policy` v `index.html`. Volitelně tag-driven `release.yml` (Win/Linux). |
| **3. Native / Systems / Real-Time / CLI** (C++ / Rust / Go) | Bez Dockeru (přímý HW/audio/GPU přístup). Deklarativní build (`CMakePresets.json` / `Cargo.toml` + lockfile), warnings-as-errors (`-Wall -Wextra -Werror` / `clippy -D warnings`), debug sanitizers (ASan/UBSan). |

2. **In-App Diagnostický Logger od Day 1:**
   - Pro JS/TS použij `templates/logger.template.ts` → `src/utils/logger.ts` (in-memory ring buffer 500 záznamů, redakce `sk-or-v1-`, `Bearer`, `JWT` s allowlistem LLM `*_tokens` metrik, `WeakSet` ochrana proti kruhovým referencím, globální zachycení chyb, `exportMarkdownReport()`). Doporučení: přidej základní unit test redakce a ring bufferu.
   - Pro C++/Rust/Python implementuj tentýž princip (ring buffer + redakce + Markdown export) idiomaticky v cílovém jazyce.
3. **Vývojářské skripty a konfigurace (`package.json` / `Makefile` / `CMakePresets.json` / `Taskfile`):**
   - Standardizované příkazy: `dev`, `build`, `lint`, `typecheck`, `test`, `test:watch`, `constraints:check` (a pro Profil 1 `docker:dev`, pro UI `test:e2e`).
4. **UI baseline (pouze pokud projekt obsahuje Web / CSS / WebView UI):**
   - Do `docs/CONSTRAINTS.md` přidej klávesovou dostupnost, viditelný focus, labely formulářů, kontrast ≥ 4.5:1 a zero critical/serious axe nález; LCP/CLS budgets jako `warn`. Automatizovaný Light/Dark Playwright + `@axe-core/playwright` audit řídí `ui-layout-guard-protocol`.
5. **i18n baseline (všechny projekty s UI — `i18n-ready` / `multi-locale`):**
   - Inicializuj statické doménové namespaces (`src/locales/<lang>/common.json`), compile-time kontrolu klíčů, validaci schématem a `<html lang>` synchronizaci (u Desktop Hybrid lehký slovník v Main + validovaný IPC). Pro `multi-locale` přidej `localeParity` test, `docs/i18n.md` a `i18n paritu` do `docs/CONSTRAINTS.md`.

---

### Fáze 6: Validace, Layout Audit, Sanity Check & Initial Commit

1. **Ověření integrity projektu (Sanity Check):**
   - Spusť aktivní validační sadu z `docs/CONSTRAINTS.md` podle zvoleného profilu:
     - **JS/TS:** `pnpm run constraints:check && pnpm run typecheck && pnpm run lint && pnpm test && pnpm run build`
     - **Python:** `uv run ruff check . && uv run pytest`
     - **Rust:** `cargo clippy -- -D warnings && cargo test`
     - **C++/CMake:** `cmake --build --preset default && ctest --preset default --output-on-failure`
   - **Trial run constraints:** na aktuálním kódu musí `docs/CONSTRAINTS.md` floor (a případný `localeParity` test u `multi-locale`) projít bez změn; čísla musí odpovídat realitě.
2. **Vizuální audit & Layout Check (pokud projekt obsahuje UI):**
   - Ověř, že kořenový layout obsahuje `overflow-hidden` a správně rozdělené flexboxy.
   - Zkontroluj, že flex položky s proměnným obsahem mají nastaveno `min-w-0`.
   - Zkontroluj v prohlížeči nebo přes DevTools, že nedochází k horizontálnímu scrollu a že z-index dialogů je konzistentní.
3. **Kontrola relativních odkazů v dokumentaci:**
   - Zkontroluj, že v `AGENTS.md`, `README.md` ani v `docs/` nejsou žádné absolutní cesty.
4. **Zobrazení přehledu vytvořených artefaktů:**
   - Vypiš strom adresářů a souborů.
5. **Návrh Conventional Commit zprávy:**
   - Např.: `chore: initialize project with AIDD v1.3 architecture, governance, ci and in-app diagnostics`
6. **Release Approval Gate:**
   - **Release readiness:** před migrací zálohuj nebo exportuj data; připrav reverzibilní migraci nebo explicitní „down“ postup; měj známou verzi, kterou lze vrátit (tag/commit); popiš rollback trigger a postup; po release proveď jeden healthcheck nebo smoke test.
   - **Vyčkej na explicitní schválení uživatele před provedením `git commit` i případného `git push`.**

---

## 4. Režim práce agenta a Autonomie (Reference pro uživatele)

Jakmile je projekt inicializován, uživatel může agenta řídit třemi standardními způsoby (s volitelným **Dual-Agent Routingem** v `AGENTS.md`: silný model pro architekturu/ADR/OpenSpec/review, ekonomický model pro atomická 1–3 souborová issues a unit testy):

### A. Interaktivní režim (`guided`)
```text
"Pojďme implementovat autentizaci uživatele."
"Oprav chybu v exportu PDF."
```
Agent provádí změny po jednotlivých logických blocích a ptá se na potvrzení klíčových rozhodnutí.

### B. Autonomní dávkový režim (`batch_run`)
```text
"batch_run: vyřeš issues #5, #8 a #12"
```
Agent aktivuje `batch-runner-protocol`:
1. Zanalyzuje vzájemné závislosti (#5 databáze $\rightarrow$ #8 byznys logika $\rightarrow$ #12 UI).
2. Spustí první issue, implementuje ho, spustí testy a vytvoří atomický commit `fix(#5): ...`.
3. Projde **Dynamic Re-evaluation Gate**: znovu načte modifikované soubory a ověří, zda se nezměnily předpoklady pro issue #8.
4. Vyřeší #8, verifikuje a commitne `feat(#8): ...`.
5. Re-evaluuje a vyřeší #12, verifikuje a commitne `fix(#12): ...`.
6. Předloží celkový souhrn dávky.

### C. Spec-Driven režim (`spec_propose` $\rightarrow$ `spec_apply` $\rightarrow$ `spec_archive`)
```text
"spec_propose: export-epub"
```
Agent aktivuje `spec-driven-protocol`:
1. Vytvoří návrh v `docs/proposals/YYYY-MM-DD-export-epub.md` obsahující Lastenheft (požadavky, meze), Pflichtenheft (Zod/TS schémata) a checklist implementace.
2. **Agent se zastaví a čeká na schválení uživatelem.**
3. Po schválení (`spec_apply: export-epub`) provede implementaci krok za krokem s testy.
4. Po dokončení verifikace (`spec_archive: export-epub`) integruje dokumentaci do `docs/specs/`.

### D. Periodický Read-Only Quality Audit & Dependency Roadmap (Post-Bootstrap)
- **Každé 2–3 milníky:** proveď read-only audit do `docs/audit/YYYY-MM-DD-quality-audit.md` s delta scorecardem (Floor, `audit` závislostí, coverage, velikost bundlu/binárky, E2E/WCAG matice, bezpečnostní hranice). Výstupem jsou konkrétní GitHub Issues, ne tiché opravy.
- **Před větší dávkou (`batch_run`):** seřaď otevřená issues v `docs/ROADMAP.md` podle technických závislostí a **matice kolizních souborů** (tooling/hygiena → bezpečnost/jádro → optimalizace → OpenSpec epicy).

---

## 5. Šablony v repozitáři skillu

Při provádění fází čerpej z připravených souborů ve složce `templates/`:
- `templates/gitattributes.template` $\rightarrow$ `.gitattributes`
- `templates/ci.template.yml` $\rightarrow$ `.github/workflows/ci.yml`
- `templates/docker-compose.template.yml` $\rightarrow$ `docker-compose.yml`
- `templates/logger.template.ts` $\rightarrow$ `src/utils/logger.ts`
- `templates/bug-fixing-protocol.template.md` $\rightarrow$ `.agents/skills/bug-fixing-protocol/SKILL.md`
- `templates/batch-runner-protocol.template.md` $\rightarrow$ `.agents/skills/batch-runner-protocol/SKILL.md`
- `templates/ui-layout-guard-protocol.template.md` $\rightarrow$ `.agents/skills/ui-layout-guard-protocol/SKILL.md`
- `templates/i18n-localization-protocol.template.md` $\rightarrow$ `.agents/skills/i18n-localization-protocol/SKILL.md`
- `templates/github-issues-protocol.template.md` $\rightarrow$ `.agents/skills/github-issues-protocol/SKILL.md`
- `templates/spec-driven-protocol.template.md` $\rightarrow$ `.agents/skills/spec-driven-protocol/SKILL.md`
- `templates/proposal.template.md` $\rightarrow$ `docs/proposals/proposal.template.md`
- `templates/AGENTS.template.md` $\rightarrow$ `AGENTS.md`
- `templates/constraints.template.md` $\rightarrow$ `docs/CONSTRAINTS.md`
- `templates/check-constraints-floor.template.mjs` $\rightarrow$ `scripts/check-constraints-floor.mjs`
- `templates/adr.template.md` $\rightarrow$ `docs/adr/NNNN-kratky-nazev.md`
