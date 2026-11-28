# CONSTRAINTS.md — Zapsaná kvalitní laťka projektu

> Závazný doplněk `AGENTS.md`. Před psaním kódu si tento soubor přečti a neoslabuj jej, aby změna prošla.
> Každý řádek s číslem musí mít spustitelný příkaz; bez příkazu je to aspirace, ne constraint.

## Floor (platí vždy, bez instalace nástrojů)

- Žádné nové `@ts-ignore`, `eslint-disable`, `# noqa` ani `# type: ignore`.
- Žádné stuby (`throw new Error("Not implemented")`), prázdné `catch` ani `TODO` místo implementace.
- Žádné skipnuté nebo smazané testy bez důvodu v commitu.
- Žádná tajemství ve zdroji (klíče, tokeny, hesla).
- Tento soubor se nesmí oslabit, aby změna prošla.

## Enforced with numbers (červená = fail)

| Dimenze | Pravidlo | Kontrola | Kdy běží |
|---|---|---|---|
| Typy | žádné nové chyby | `pnpm typecheck` | před commitem |
| Lint | žádné nové chyby | `pnpm lint` | před commitem |
| Testy | všechny projdou | `pnpm test` | před commitem |
| Build | úspěšný build | `pnpm build` | před commitem |
| Coverage ratchet | nesmí klesnout pod dnešní hodnotu | `pnpm test -- --coverage` | před commitem |

## Measured, not yet enforced (report, ne fail)

| Dimenze | Dnešní hodnota | Směr | Kontrola |
|---|---|---|---|
| Changed-lines coverage | [doplnit] | ≥ 80 % | `pnpm test -- --coverage` |
| LCP (UI) | [doplnit] | ≤ 2500 ms | Lighthouse / Playwright |
| CLS (UI) | [doplnit] | ≤ 0.1 | Lighthouse / Playwright |
| A11y (UI) | [doplnit] | 0 critical/serious | axe |
| Závislosti | [doplnit] | 0 high/critical | `pnpm audit` |

> Volitelné dimenze lze vypnout. `## Floor` platí vždy. Výchozí stav je `warn`, ne `fail`.

## UI baseline (pouze pokud projekt obsahuje UI)

- Klávesová dostupnost a viditelný focus.
- Labely formulářů a kontrast ≥ 4.5:1.
- Žádný critical/serious nález v axe.
- LCP ≤ 2500 ms a CLS ≤ 0.1 — jako `warn`, ne `fail`.

## Exceptions (bez ownera a expirace výjimka neexistuje)

| ID | Pravidlo | Cesta | Důvod | Owner | Expiry |
|---|---|---|---|---|---|
| EX-001 | [pravidlo] | [cesta] | [důvod] | [owner] | [YYYY-MM-DD] |
