# Changelog

Všechny významné změny projektu **AIDD Project Architect**.

Formát vychází z [Keep a Changelog](https://keepachangelog.com/cs/1.1.0/) a projekt používá [sémantické verzování](https://semver.org/lang/cs/).

## [Unreleased]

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

[Unreleased]: https://github.com/Bigblue007/aidd-project-architect/compare/v1.1...HEAD
[1.1]: https://github.com/Bigblue007/aidd-project-architect/compare/v1.0...v1.1
[1.0]: https://github.com/Bigblue007/aidd-project-architect/releases/tag/v1.0
