---
name: i18n-localization-protocol
description: "Pravidla lokalizace (i18n), práce s UI texty, CLDR pluralizace a ochrany parity slovníků. Triggery: i18n, lokalizace, překlad, texty, jazyk, locale, pluralizace, copy."
---

# Lokalizační protokol & Práce s textem (i18n Protocol)

> **Cíl:** Zabránit drahému zpětnému přepisování hardcoded textů, driftu překladů a rozbitému slovosledu či layoutu napříč jazyky.
> **Kdy platí:** Vždy u projektů s UI (`i18n-ready` jako výchozí režim od prvního řádku kódu, nebo `multi-locale`). Přeskakuje se pouze u čistě headless CLI/DSP projektů bez uživatelského rozhraní.

---

## 1. Jazyková disciplína & Hranice textů

| Oblast | Jazyk / Zdroj | Pravidlo |
|---|---|---|
| **Kód, identifikátory, klíče JSON, technické logy (`logger`), stack traces, API/IPC kódy** | **Vždy anglicky** | Nikdy nelokalizuj vývojářský `logger`, strojové chybové kódy ani interní typy — zachováš čitelnost diagnostiky a stabilitu testů. |
| **Viditelné UI texty, formuláře, `placeholder`, `title`/tooltipy, `aria-label`, uživatelské chyby, prázdné stavy, nativní systémové dialogy** | **Výhradně přes i18n klíče** | Zákaz hardcoded textů v komponentách a UI helperech od 1. řádku kódu. Výchozí jazyk slovníku dle projektu (obvykle `cs` nebo `en`). |
| **Dokumentace (`docs/`, `README.md`, ADR)** | **Dle volby projektu** | Typicky česky nebo anglicky, konzistentně v celém repozitáři. |
| **Doménové konvence nezávislé na jazyku UI** | **Vlastní nastavení / store** | Hudební notace (`C`/`Cmaj7`/`H`/`B`), fyzikální jednotky či kódy nevaž na `locale`. |
| **Datové katalogy, presety a entity v DB** | **Stabilní `id` (slug)** | V datech drž jazykově neutrální `id`; název a popis překládej až v UI vrstvě podle `id`, aby datová schémata a unit testy zůstaly nedotčené. |

---

## 2. Architektura slovníků & Fail-Fast kontrakty

- **Doménové namespaces místo monolitu:** Rozděl slovníky podle oblastí (např. `src/locales/<lang>/{common,modals,<domena>}.json`). Zákaz jednoho obřího `translation.json` (Context Hygiene pro AI agenty).
- **Offline-first & CSP-safe:** U SPA a Desktop aplikací bal slovníky staticky do bundlu bez runtime HTTP fetchů (pokud není výslovný požadavek na externí CMS) — nulový dopad na `Content-Security-Policy`.
- **Typová bezpečnost & Fail-Fast:**
  - Zapni compile-time kontrolu klíčů (např. TypeScript `CustomTypeOptions` u `i18next`, generované typy v `next-intl` / `fluent-rs` / Qt).
  - Nastav `returnNull: false` (nebo ekvivalent) — žádný tichý fallback na prázdný řetězec (`?? ""`).
  - Validuj slovníky a preferenci jazyka schématem (Zod / Pydantic) proti prázdným řetězcům (`z.string().trim().min(1)`).

---

## 3. Pluralizace, interpolace & formátování

- **Nativní CLDR pluralizace (`Intl.PluralRules` / ICU):** Používej standardní plurálové tvary daného jazyka (`_one`, `_few`, `_other` pro `cs`; `_one`, `_other` pro `en`). **Zákaz** ručních funkcí typu `if (count === 1) ... else if (count < 5) ...`.
- **Zákaz konkatenace vět:** Nikdy neskládej větu z fragmentů (`t('found') + ' ' + n + ' ' + t('items')`) — rozbíjí slovosled v cizích jazycích. Vždy piš celou větu s pojmenovanými placeholdery (`{{count}}`, `{{name}}`).
- **Čísla, data a měny:** Formátuj výhradně přes standardní `Intl.NumberFormat` / `Intl.DateTimeFormat` s aktivním `locale`, nikoli ručními regexy.

---

## 4. Stav, přepínání & hranice procesů

- **Preference & autodetekce:** Ukládej preferenci `'auto' | <podporované jazyky>` s čistou autodetekcí (explicitní mapování příbuzných jazyků, např. `sk* → cs`, jinak fallback). Při poškozeném záznamu v storage zaloguj `logger.warn` a bezpečně obnov `'auto'`.
- **Přístupnost (`<html lang>`):** Při startu i každém přepnutí jazyka synchronizuj `document.documentElement.lang = resolvedLocale` a překládej všechny `aria-label` a `title`.
- **Desktop Hybrid / Backend hranice:** V Electron/Tauri Main procesu nebo backendu nepoužívej těžký UI i18n framework — stačí lehký typovaný slovník (`mainStrings.ts`) pro systémové dialogy synchronizovaný přes schématem validovaný IPC kanál (`app:set-locale`) nebo hlavičku `Accept-Language`.

---

## 5. Automatizovaný Parity Guard (povinný pro `multi-locale`)

Jakmile projekt podporuje 2+ jazyky, musí unit test (`src/locales/localeParity.test.*` běžící v CI) hlídat všechny 4 invarianty:

```ts
// Referenční osnova (Vitest + Zod / přizpůsob cílovému stacku):
// 1. Validace schématem: každý balíček projde LocalePackSchema.parse(pack) (0 prázdných hodnot).
// 2. 100% shoda normalizovaných klíčů (po odebrání _zero/_one/_two/_few/_many/_other) napříč všemi namespaces a jazyky.
// 3. Kompletnost CLDR plurálových kategorií: pro každý pluralizovaný základ existují všechny povinné tvary (cs: one/few/other, en: one/other).
// 4. 100% shoda interpolačních placeholderů ({{var}}) mezi všemi jazyky pro každý klíč.
```

> Pro E2E determinismus a kontrolu přetečení delších překladů (CS/DE bývají o 20–35 % delší než EN) viz `ui-layout-guard-protocol` §5.

---

## 6. Každodenní checklist agenta

### A. Přidání nebo úprava UI textu
1. Vyber správný doménový namespace (nevytvářej duplicitní klíče v `common`, pokud text patří do modálu/domény).
2. Vytvoř anglický sémantický klíč (`camelCase` / `dot.notation`) a doplň text do **všech** aktivních jazyků najednou (včetně `aria-label`, `title` a CLDR plurálů).
3. Ověř, že delší varianta textu nepřetéká kontejner (`min-w-0`, `truncate`, bez zalomení `<header>`).
4. Spusť `typecheck` + `localeParity` test.

### B. Přechod z `i18n-ready` na `multi-locale` (nebo přidání dalšího jazyka)
1. Založ složku `src/locales/<lang>/` se všemi namespaces, schématem a `docs/i18n.md`.
2. Rozšiř `SupportedLocaleSchema`, registr `resources`, autodetekci, přepínač v nastavení a případný `mainStrings` slovník.
3. Aktivuj/rozšiř `localeParity` test v CI, doplň řádek `i18n parita` do `docs/CONSTRAINTS.md` a přidej 1 E2E test přepnutí jazyka.
