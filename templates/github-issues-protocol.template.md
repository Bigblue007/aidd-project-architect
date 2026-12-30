---
name: github-issues-protocol
description: "Standardizovaný protokol pro správu chyb, úkolů a připomínek přes GitHub CLI (gh). Triggery: issue, issues, gh, github, bug tracker, úkoly."
---

# GitHub Issues Protocol

> **Cíl:** Poskytnout čistý, strukturovaný a tokenově šetrný způsob správy chyb, vylepšení a úkolů přes oficiální GitHub CLI (`gh`).

---

## 1. Zásady práce s Issues

1. **Jediný zdroj požadavků:**
   - Každá nová netriviální připomínka, hlášení chyby nebo námět na novou funkci dostane své číslo issue (např. `#12`).
   - Commity se odkazují na issue: `fix(#12): <popis>` nebo `feat(#15): <popis>`.
2. **Práce přes GitHub CLI (`gh`) nebo GitHub MCP:**
   - Využívej oficiální `gh` CLI (nebo GitHub MCP, pokud je dostupné) s autorizovaným účtem.
   - Příklad výpisu otevřených issues:
     ```bash
     gh issue list --state open --limit 10
     ```
   - Příklad čtení detailu issue:
     ```bash
     gh issue view <číslo>
     ```
   - Příklad založení nového issue:
     ```bash
     gh issue create --title "Chyba: ..." --body "Kroky k reprodukci..." --label "bug"
     ```
   - Příklad přidání komentáře:
     ```bash
     gh issue comment <číslo> --body "Stav řešení..."
     ```
   - Příklad uzavření:
     ```bash
     gh issue close <číslo> --comment "Vyřešeno v commitu <hash>."
     ```
3. **Zákaz tokenových přepadů:**
   - Nikdy nenačítej desítky issues naráz do kontextu modelu bez stránkování (`--limit 10`).
   - Vždy filtruj konkrétní stav a pracuj cíleně s konkrétním issue.

---

## 2. Doporučené štítky (Labels)

- **Typ:** `bug`, `feat`, `refactor`, `security`, `docs`, `chore`
- **Priorita:** `priority:critical`, `priority:high`, `priority:medium`, `priority:low`
- **Agent routing (volitelné):** `agent:frontier` (architektura, ADR, OpenSpec, bezpečnost) / `agent:fast` (atomické 1–3 souborové úkoly, bugfixy, unit testy) — případně názvy konkrétních nástrojů týmu.

---

## 3. Povinná struktura delegovatelného Issue

Každé issue určené pro delegaci (zejména menšímu / ekonomickému modelu) musí obsahovat:
1. **Kontext & cíl** (2–3 věty).
2. **Dotčené soubory** (přesné relativní cesty, max 3–5 souborů).
3. **Acceptance Criteria** (ověřitelný checklist).
4. **Verification command** (přesný příkaz z `docs/CONSTRAINTS.md`, který musí vrátit exit code `0`).
