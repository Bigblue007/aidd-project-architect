---
name: ui-layout-guard-protocol
description: "Vizuální audit, ochrana layoutu a prevence nechtěného přetékání či překrývání prvků v UI. Triggery: layout, ui, css, overflow, scroll, překryv, z-index, vizuální audit."
---

# UI Layout Guard & Visual Audit Protocol

> **Cíl:** Zajistit, aby aplikace měla stabilní, responzivní layout bez nechtěného horizontálního scrollu, bez překrývání prvků a s jasnou hierarchií vrstev (z-index) napříč všemi zařízeními.

---

## 1. Pravidlo 1: Striktní uzavření viewportu a Single-Scroll-Owner

U aplikací typu dashboard, editor, webová pracovní plocha či herní rozhraní nesmí kořenový prvek okna NIKDY nechtěně přetékat a každý pohled má **jediného vlastníka vertikálního scrollu**:
- **Root Container:**
  ```tsx
  <div className="h-screen w-screen overflow-hidden flex flex-col bg-background text-foreground">
    <Header className="shrink-0" />
    <main className="flex-1 min-w-0 min-h-0 flex overflow-hidden">
      {/* Vnitřní panely */}
    </main>
    <Footer className="shrink-0" />
  </div>
  ```
- **Zákaz `h-[calc(100vh-...)]`:** Výška panelů musí vycházet z flex rodiče (`h-full min-h-0`), nikdy z pevně odečtené výšky hlavičky.
- **Zlaté pravidlo vnitřního scrollu (Single-Scroll-Owner):**
  Každý posuvný panel uvnitř flex kontejneru **MUSÍ mít `min-h-0`** a **`overflow-y-auto`**. Žádný aktivní vertikální scrollovací kontejner nesmí obalovat další dlouhý vertikální scrollovací kontejner (např. `div.overflow-y-auto` kolem `textarea` editoru).

---

## 2. Pravidlo 2: Flexbox Overflow Prevention (`min-w-0`) & Header bez ořezu

Nejčastější příčinou nechtěného horizontálního scrollbaru na celé stránce je flexbox položka s dlouhým textem nebo tabulkou:
- Jakýkoliv flex potomní prvek obsahující text, tagy, cesty k souborům nebo tabulku **MUSÍ mít třídu `min-w-0`** (nebo `overflow-hidden truncate`).
- Tlačítka a badge v `<header>` a toolbarech musí používat `whitespace-nowrap`, aby se na užších šířkách nelámaly do 2–3 řádků a nepřetékaly (`header.scrollWidth <= header.clientWidth`).

---

## 3. Pravidlo 3: Sémantická Z-Index Stupnice (Stacking Context)

Zákaz náhodných hodnot typu `z-[9999]`, `z-[999]`, které vedou k válce z-indexů a překrývání dialogů:

| Třída / Hodnota | Název vrstvy | Použití |
|---|---|---|
| `z-0` / `z-base` | Základní obsah | Text, karty, gridy, běžné komponenty |
| `z-10` / `z-dropdown` | Lokální nabídky | Rozbalovací menu, autocomplete našeptávač |
| `z-20` / `z-sticky` | Připnuté lišty | Pevný header, postranní navigace (sidebar) |
| `z-30` / `z-drawer` | Výsuvné panely | Boční detailní panely (drawer, sheet) |
| `z-40` / `z-backdrop` | Podklad modálů | Tmavý backdrop (`fixed inset-0 bg-black/60`) |
| `z-50` / `z-modal` | Modální okna | Dialogy, potvrzovací okna, editační modály |
| `z-60` / `z-toast` | Globální notifikace | Toast alerts, in-app error bannery |

---

## 4. Pravidlo 4: In-App Dev Layout Guardian (Detekce v reálném čase)

Do kořenové komponenty aplikace (pouze v `development` režimu) vlož lehký detektor s deduplikací varování a cleanup funkcí pro `useEffect`:

```tsx
// src/utils/devLayoutGuardian.ts
export function initLayoutGuardian(): () => void {
  if (!import.meta.env?.DEV || typeof window === 'undefined') return () => {};

  let lastKey = '';
  const warnOnce = (key: string, message: string) => {
    if (key === lastKey) return;
    lastKey = key;
    console.warn(message);
  };

  const checkLayout = () => {
    const docWidth = document.documentElement.clientWidth;
    const scrollWidth = document.documentElement.scrollWidth;
    if (scrollWidth > docWidth + 1) {
      warnOnce(
        `doc:${docWidth}:${scrollWidth}`,
        `[Layout Guardian] Horizontální scroll: viewport ${docWidth}px, obsah ${scrollWidth}px.`
      );
      return;
    }

    const header = document.querySelector('header');
    if (header && header.scrollWidth > header.clientWidth + 1) {
      warnOnce(
        `header:${header.clientWidth}:${header.scrollWidth}`,
        `[Layout Guardian] Přetečení <header>: ${header.clientWidth}px / ${header.scrollWidth}px.`
      );
      return;
    }

    for (const panel of document.querySelectorAll('[data-collapsed-panel]')) {
      const label = panel.querySelector('.vertical-label');
      if (!label) continue;
      const pr = panel.getBoundingClientRect();
      const lr = label.getBoundingClientRect();
      const overflowPx = Math.round(Math.max(0, pr.left - lr.left, lr.right - pr.right));
      if (overflowPx > 1) {
        const id = panel.getAttribute('data-collapsed-panel') ?? 'unknown';
        warnOnce(`panel:${id}:${overflowPx}`, `[Layout Guardian] Přetečení sbaleného panelu "${id}" o ${overflowPx}px.`);
        return;
      }
    }
  };

  window.addEventListener('resize', checkLayout);
  const interval = setInterval(checkLayout, 4000);
  const timeout = setTimeout(checkLayout, 1000);
  return () => {
    window.removeEventListener('resize', checkLayout);
    clearInterval(interval);
    clearTimeout(timeout);
  };
}
```

---

## 5. Pravidlo 5: Automatizovaný Playwright + `@axe-core/playwright` Audit

Při změnách shellu, navigace, stylů, témat nebo modálů ověřuj produkční build (`preview`) automatizovanou E2E sadou (`pnpm run test:e2e`):

1. **Testovací matice (nikdy jen výchozí obrazovka!):**
   - **Všechny klíčové pohledy, záložky i modály** × **Light i Dark režim** × min. **2–3 rozlišení** (např. `1920×1080`, `1366×768` / `1280×720`, příp. `1024×768` nebo mobil `390×844` dle cíle aplikace).
   - *Varování:* Netestuj Light režim jen na úvodní obrazovce — kontrastní chyby se často skrývají na vedlejších záložkách, aktivních stavech a modálech.
2. **Povinné aserce:**
   - `0` horizontální overflow dokumentu i vnitřního `<header>` / toolbarů,
   - `0` vnořených vertikálních scrollbarů,
   - `0` `console.error` a `0` `pageerror`,
   - `0` critical/serious nálezů WCAG 2.1 AA (`wcag2a`, `wcag2aa` přes `@axe-core/playwright`).
3. **Vizuální kontrola screenshotů:**
   - Ukládej screenshoty do `test-results/` (mimo git) a u velkých UI změn zkontroluj klíčové PNG vizuálně.
4. **Lokalizační determinismus (při aktivním i18n):**
   - V `playwright.config.ts` vždy nastav explicitní `locale` (např. `'cs-CZ'`), aby CI v headless `en-US` nerozbíjelo testy.
   - Preferuj stabilní selektory (`id`, `data-testid`, ARIA role) místo textových selektorů v jednom jazyce; u `multi-locale` přidej 1 E2E smoke test přepnutí jazyka a ověř `0` horizontálního overflow u delších překladů (CS/DE bývají o 20–35 % delší než EN).
