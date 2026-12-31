# Changelog

Všechny významné změny projektu **AIDD Project Architect**.

Formát vychází z [Keep a Changelog](https://keepachangelog.com/cs/1.1.0/) a projekt používá [sémantické verzování](https://semver.org/lang/cs/).

## [Unreleased]

## [1.3] - 2027-01-01

### Added
- Nová podmíněná šablona `templates/i18n-localization-protocol.template.md` (jazyková disciplína, zákaz hardcoded UI textů, doménové namespaces, offline-first statické slovníky, CLDR pluralizace, hranice procesů a automatizovaný Parity Guard).
- Výchozí **`i18n-ready`** strategie lokalizace pro všechny projekty s UI ve Fázi 1 (`i18n-ready` / `multi-locale`, bez varianty `none` pro UI; přeskočitelné jen u čistě headless CLI/DSP projektů).
- Plán upgradu `docs/plans/2027-01-01-aidd-v1.3-i18n-upgrade.md`.

### Changed
- `SKILL.md` a `README.md` na verzi 1.3 (inspirace rozšířena o Harmonia Desktop `v0.7.2` / Issue `#54`).
- `templates/AGENTS.template.md`: přidán Non-negotiable č. 10 (*Jazyková disciplína & Lokalizace*: kód/klíče/logy vždy anglicky, dokumentace a UI texty dle projektu přes i18n), řádek ve `Skill Routing Table`, `src/locales/` ve vrstvení a bod v `DoD`.
- `templates/constraints.template.md`: přidán volitelný řádek `i18n parita` (pro `multi-locale`) a pravidlo `<html lang>` / `aria-label` / zákaz hardcoded UI textů v `UI baseline`.
- `templates/ui-layout-guard-protocol.template.md`: přidán bod 4 v §5 (*Lokalizační determinismus* — explicitní `locale` v `playwright.config.ts`, stabilní selektory a smoke kontrola přetečení delších překladů).
- `templates/proposal.template.md`: přidán guardrail checkbox *i18n & Texty* v §3.

## [1.2] - 2026-12-30

### Added
- 3 Runtime profily ve Fázi 1 a Fázi 5 (`Web / Server-DB`, `Desktop Hybrid`, `Native / Systems / Real-Time / CLI`) + podpora `C++ / CMake` ve Fázi 1, 6 a `templates/ci.template.yml`.
- Zero-dependency Floor Guard `templates/check-constraints-floor.template.mjs` (zakázané direktivy, `as unknown as`, stuby, prázdné `catch`, `TODO`, podezřelé klíče, absolutní cesty v odkazech `docs/`).
- Volitelný `e2e` job (Playwright + upload artefaktů) v `templates/ci.template.yml`.
- Volitelný Dual-Agent Routing (frontier vs. ekonomický model) a pravidlo Context Hygiene v `templates/AGENTS.template.md`; rozšířená taxonomie štítků a 4bodový formát delegovatelného issue v `templates/github-issues-protocol.template.md`.
- Periodický read-only Quality Audit (`docs/audit/`) a Dependency Roadmap (`docs/ROADMAP.md`) v `SKILL.md` §4 D.
- Plán upgradu `docs/plans/2026-12-30-aidd-v1.2-upgrade.md`.

### Changed
- `SKILL.md` a `README.md` na verzi 1.2 (inspirace rozšířena o StoryForge `v0.9.0` a Harmonia Desktop `v0.7.1`).
- `templates/ui-layout-guard-protocol.template.md`: Single-Scroll-Owner, ochrana `<header>`, vylepšený `devLayoutGuardian` s deduplikací a cleanupem, automatizovaný Playwright + `@axe-core/playwright` audit (Light + Dark × všechny pohledy/modály).
- `templates/ci.template.yml`: odstraněna hardcoded verze `pnpm v9` (čte `packageManager`), přidány kroky `constraints:check` a `pnpm audit --audit-level=high`.
- `templates/constraints.template.md`: `as unknown as` a absolutní cesty ve Floor; `Floor Guard` a volitelný `E2E Layout & WCAG` v Enforced; velikost bundlu/binárky v Measured.
- `templates/AGENTS.template.md`: pravidlo Context7 MCP, explicitní `git commit`/`git push`/bump verze v `Boundaries`, relativní cesty v `Skill Routing Table`, přehled linterů napříč stacky.
- `templates/spec-driven-protocol.template.md` a `templates/proposal.template.md`: index `docs/specs/README.md`, archivace do `docs/proposals/archive/`, licence a Context7 ověření, `sizing`/`agent`/`verify` v tasklistu.
- `templates/batch-runner-protocol.template.md` a `templates/bug-fixing-protocol.template.md`: vyjasnění commit vs. push, `eslint-disable`, C++/CMake příklad a odkaz na `docs/CONSTRAINTS.md`.

### Fixed
- `templates/logger.template.ts`: allowlist pro LLM metriky `*_tokens` (už necenzuruje `prompt_tokens`/`completion_tokens`/`total_tokens`), `WeakSet` ochrana proti kruhovým referencím, redakce JWT a `sk-or-v1-`, bezpečná serializace `Error`.
- `README.md`: opraven odkaz `docs/protocols/` → `.agents/skills/` a globální cesta `~/.gemini/config/skills/` → `~/.agents/skills/`.

## [1.1] - 2026-11-28

### Added
- Rozhodovací gatey G1–G4 a intent gate ve Fázi 1.
- Zapsaná kvalitní laťka `docs/CONSTRAINTS.md` s anti-gaming floor, čísly a výjimkami.
- Verification matrix s důkazy pro každou fázi.
- Task sizing, vertical slices a checkpointy v obou prováděcích protokolech.
- Bezpečnostní boundaries (Always / Ask first / Never) a dependency discipline.
- ADR šablona a release readiness checklist.
- Pravidlo ověřování rozhodnutí proti zdrojům a značení `neověřeno`.
- `CHANGELOG.md`.

### Changed
- `SKILL.md` a `README.md` na verzi 1.1.
- Šablony `AGENTS`, `proposal`, `spec-driven-protocol`, `batch-runner-protocol` a `docker-compose` rozšířeny.
- Docker dev služba si drží polling, loopback, limity, bind-mount i anonymní volume; hardening je jen pro prod.

## [1.0] - 2026-11-28

### Added
- Hlavní metodika `SKILL.md` s 8 pilíři a 6 fázemi.
- `README.md` s představením balíčku a tabulkou šablon.
- 11 šablon v `templates/`: `AGENTS`, `proposal`, `spec-driven`, `batch-runner`, `bug-fixing`, `ui-layout-guard`, `github-issues`, `docker-compose`, `ci`, `logger`, `gitattributes`.

[Unreleased]: https://github.com/Bigblue007/aidd-project-architect/compare/v1.3...HEAD
[1.3]: https://github.com/Bigblue007/aidd-project-architect/compare/v1.2...v1.3
[1.2]: https://github.com/Bigblue007/aidd-project-architect/compare/v1.1...v1.2
[1.1]: https://github.com/Bigblue007/aidd-project-architect/compare/v1.0...v1.1
[1.0]: https://github.com/Bigblue007/aidd-project-architect/releases/tag/v1.0
