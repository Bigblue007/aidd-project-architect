# Spec Proposal: [Název Funkce / Modulu]

- **ID:** `PROP-[YYYYMMDD]-[nazev]`
- **Autor / Iniciátor:** [Uživatel / AI Agent]
- **Datum návrhu:** [YYYY-MM-DD]
- **Status:** `DRAFT` (Čeká na schválení) | `APPROVED` | `IMPLEMENTED`
- **Dotčené moduly:** [např. `src/types/`, `src/store/`, `src/components/export/`]

---

## 1. Záměr a Rozsah (Lastenheft / User Requirements)

### 1.1 Problém a Kontext
*Popiš stručně, jaký problém řešíme a jakou hodnotu nová funkce přináší.*

### 1.2 Klíčové požadavky (Must-Have)
- [ ] Požadavek 1: ...
- [ ] Požadavek 2: ...
- [ ] Požadavek 3: ...

### 1.3 Hranice záběru (Out of Scope / Co v této fázi neděláme)
- *Výslovně uveď, co se v této fázi NEBUDE implementovat, aby se předešlo feature creepu.*

---

## 2. Technické řešení & Datové kontrakty (Pflichtenheft)

### 2.1 Datové struktury & Schémata (Zod / TypeScript)
```typescript
// Přesná definice datového kontraktu před psaním kódu:
export interface FeatureConfig {
  id: string;
  enabled: boolean;
  // ...
}
```

### 2.2 Zvolené knihovny a závislosti
- Knihovna X (verze Y, licence Z, ověřeno přes Context7 YYYY-MM-DD) — Důvod volby: ...

### 2.3 Architektonický dopad & Komponenty
- **Types:** `src/types/...`
- **Services / Logic:** `src/services/...`
- **State Store:** `src/store/...`
- **UI:** `src/components/...`

### 2.4 Open Questions / Nejasnosti
- [ ] Otázka: ... — Jak byla ověřena: ...
- [ ] Otázka: ... — Jak byla ověřena: ...

---

## 3. Ochranné mantinely (Guardrails)

- [ ] **Fail-Fast:** Vstupní data validována schématem, žádné tiché polyfilly `||`.
- [ ] **UI Layout:** Dodržen `min-w-0` u flex prvků a z-index stupnice (pokud obsahuje UI).
- [ ] **i18n & Texty:** Kód/klíče/logy anglicky; žádné hardcoded UI texty; nové klíče a CLDR plurály doplněny ve všech aktivních jazycích vč. parity testu (pokud obsahuje UI).
- [ ] **Bezpečnost:** Žádné citlivé tokeny v kódu ani v logu.

---

## 4. Kontrolní seznam implementace (Tasklist — Vertical Slices)

- [ ] **Task 1 (`S`, 1–2 soubory, agent: frontier/fast):** Typy + validační schéma + unit test (`verify: ...`).
- [ ] **Task 2 (`M`, 2–4 soubory, agent: frontier/fast):** Core logika + testy (`verify: ...`).
- [ ] **Task 3 (`S`, 1–2 soubory, agent: fast):** Propojení se stavem / UI s ošetřením layoutu (`verify: ...`).
- [ ] **Checkpoint:** Plná verifikace dle `docs/CONSTRAINTS.md` (floor, lint, typecheck, test, build).
