# 🚀 AIDD Project Architect

> **Švýcarský nožík pro rozumné hobby vajbkódění v Antigravity, Cursoru, Claude Code a Copilotu.**  
> *Protože kódovat s AI je boží zábava – dokud se projekt po třetím víkendu nezhroutí pod náporem halucinací, rozbitých stylů a zapomenutého kontextu.*

---

## 🎯 O co jde?

Určitě to znáš: otevřeš editor, napíšeš do chatu své vysněné zadání, AI agent začne zběsile generovat desítky souborů a první hodinu to vypadá jako naprosté kouzlo. Jenže pak:
- Agent začne „opravovat“ chyby tím, že ti přepíše půlku funkčního kódu.
- UI se při zmenšení okna rozpadne do nekonečného vodorovného scrollu.
- Po restartu chatu agent zapomene, co vlastně stavěl, a začne vymýšlet nová rozhraní.
- A když mu zadáš tři úkoly naráz, třetím úkolem ti spolehlivě rozbije ten první.

**AIDD Project Architect** je lehká metodika a sada šablon (vycházející z reálného vývoje projektů v roce 2026), která do tvého projektu od první minuty vryje osvědčená pravidla hry.

---

## 🧠 8 pilířů rozumného vajbkódění

1. **Jediná Ústava (`AGENTS.md`):**  
   Centrální pravidla projektu. Žádné zmatené instrukce na deseti místech. Cursor, Antigravity i Claude Code čtou tentýž zdroj pravdy.
2. **Modulární dovednosti (Skills / Runbooky):**  
   Pravidla pro opravu chyb nebo správu issues žijí v oddělených souborech a nezaplevelují kontextové okno modelu.
3. **Fail-Fast namísto tichých záplat:**  
   Zákaz lepení chybějících dat operátory `||` nebo `?? ""`. Když je něco špatně, systém musí zařvat hned, ne potichu spadnout o tři vrstvy dál. Zapsaná laťka `docs/CONSTRAINTS.md` navíc hlídá čísla a brání oslabení testů či tichým stubům.
4. **Chirurgický bugfix (Laser Focus):**  
   Při opravě chyby má agent přísný zákaz dělat nevyžádaný plošný refaktoring okolního kódu.
5. **Autonomní dávky s pojistkou (`batch_run`):**  
   Když zadáš agentovi více issues naráz, po každém vyřešeném úkolu znovu zkontroluje stav kódu (**Dynamic Re-evaluation Gate**), aby novou změnou nerozbil to, co právě opravil. Každý krok má důkaz (verification matrix) a checkpoint po 2–3 taskech.
6. **Vizuální strážce layoutu (UI Layout Guard):**  
   Pravidla pro flexbox (`min-w-0`), uzavřený viewport bez nechtěného scrollu celého okna a sémantický Z-index (0 až 60), aby ti dialogy nepřekrývaly notifikace.
7. **In-App diagnostika od Day 1:**  
   Lehký in-memory ring buffer (500 záznamů v RAM) s automatickou cenzurou API klíčů a tlačítkem *Kopírovat report pro AI*, takže při chybě nemusíš nic složitě lovit v konzoli.
8. **OpenSpec (Spec-Driven Development) pro velké nápady:**  
   Když chceš postavit velký modul, agent nejprve v Markdownu navrhne *Lastenheft* (požadavky a hranice) + *Pflichtenheft* (Zod schémata a checklist). Ty mu to za minutu schválíš, a teprve pak jde kódovat.

---

## 📦 Co balíček obsahuje

Aktuální verze balíčku: **AIDD v1.3** (Leden 2027) — podporuje **3 Runtime profily** (*Web / Server-DB*, *Desktop Hybrid*, *Native / Systems / Real-Time / CLI*), výchozí **`i18n-ready` lokalizaci** pro UI projekty a volitelný **Dual-Agent Routing** (silný model pro architekturu/OpenSpec/review vs. rychlý model pro atomická issues).

V adresáři `templates/` najdeš připravené stavební kameny:

| Šablona | Co řeší v novém projektu |
|---|---|
| `AGENTS.template.md` | Autoritativní ústava projektu pro AI agenty (vč. Context7 pravidla a Dual-Agent Routingu) |
| `constraints.template.md` | Zapsaná kvalitní laťka s čísly, anti-gaming floor a výjimkami |
| `check-constraints-floor.template.mjs` | Zero-dependency Node ESM skript vynucující `CONSTRAINTS.md` Floor v CI |
| `adr.template.md` | Záznam architektonických rozhodnutí (ADR) pro nezvratná rozhodnutí |
| `docker-compose.template.yml` | Kontejner s live HMR pro Windows Docker Desktop (`polling: true`), loopback vazbou `127.0.0.1` a limity paměti |
| `ci.template.yml` | GitHub Actions workflow (lint, Floor Guard, audit, typy, testy, build + volitelný E2E job a Python/Rust/C++ bloky) |
| `logger.template.ts` | In-App diagnostický logger s ring bufferem, `WeakSet` ochranou, LLM `*_tokens` allowlistem a Markdown exportem |
| `bug-fixing-protocol.template.md` | Chirurgický postup odstraňování chyb bez plošného přepisování |
| `batch-runner-protocol.template.md` | Autonomní odbavování dávek úkolů s re-evaluací závislostí |
| `ui-layout-guard-protocol.template.md` | Single-Scroll-Owner, `min-w-0`, Z-index 0–60 a automatizovaný Playwright + `@axe-core/playwright` audit (vč. i18n determinismu) |
| `i18n-localization-protocol.template.md` | Pravidla lokalizace (`i18n-ready` / `multi-locale`), jazyková disciplína, doménové namespaces, CLDR plurály a Parity Guard |
| `spec-driven-protocol.template.md` | OpenSpec životní cyklus (`docs/specs/README.md`, `docs/proposals/archive/`) pro velká zadání |
| `proposal.template.md` | Šablona pro strukturovaný návrh nové funkce před psaním kódu |
| `github-issues-protocol.template.md` | Práce s GitHub Issues přes `gh` CLI / MCP, taxonomie štítků a formát delegovatelného issue |
| `gitattributes.template` | Ochrana před konflikty konců řádků (LF vs CRLF) mezi Windows a Linuxem |

Podrobnosti o změnách najdeš v [CHANGELOG.md](./CHANGELOG.md).

---

## 🛠️ Jak to použít

### 1. Inicializace nového projektu (Scaffolding)

Podle toho, jaký AI nástroj preferuješ, máš několik elegantních možností, jak nový projekt založit:

#### A. Google Antigravity IDE (přes globální skill)
Skill naklonuj nebo zkopíruj do své sdílené globální složky dovedností:
```bash
# Sdílené globální umístění (Antigravity i další multi-agent nástroje):
~/.agents/skills/aidd-project-architect/
```
Při zakládání nového projektu v prázdném adresáři jen v chatu napíšeš:
```text
/aidd-project-architect
```
Agent tě interaktivně provede všemi 6 fázemi (od volby stacku přes git, ústavu, docker, diagnostiku až po ověřený initial commit).

#### B. Claude Code (přes Custom Command)
V Claude Code můžeš využít vestavěný systém globálních slash commandů:
1. Zkopíruj `SKILL.md` (nebo vytvoř odkaz) do:
   ```bash
   ~/.claude/commands/aidd-project-architect.md
   ```
2. V prázdném adresáři pak v chatu stačí zavolat:
   ```text
   /aidd-project-architect
   ```

#### C. Cursor, Windsurf, VS Code / GitHub Copilot
Tyto editory nemají souborový systém pro dynamické globální skilly se samostatnými slash commandy. Scaffolding v nich můžeš spustit dvěma způsoby:
- **Jako GitHub Template:** Klikni na tomto repozitáři na **Use this template** (nebo repozitář naklonuj), otevři editor a v chatu zadej:
  > *„Přečti si SKILL.md a proveď scaffolding nového projektu.“*
- **Přes odkaz na lokální SKILL.md:** Pokud máš tento repozitář naklonovaný lokálně (např. v `~/skills/aidd-project-architect`), v novém prázdném projektu v editoru zadej:
  > *„Přečti si instrukce v @~/skills/aidd-project-architect/SKILL.md a inicializuj tento projekt.“*

---

### 2. Multi-Agent podpora v již založeném projektu

Po dokončení scaffoldingu je v kořeni projektu vygenerována centrální ústava **`AGENTS.md`** a v `.agents/skills/` jsou uloženy specializované protokoly (chirurgický bugfix, batch runner, UI guard atd.).

Aby tato pravidla automaticky respektovaly všechny různé nástroje, v projektu zůstávají tenké jednořádkové ukazatele:
- **Claude Code:** soubor `CLAUDE.md` s odkazem `Viz ./AGENTS.md`.
- **Cursor:** soubor `.cursorrules` s odkazem `Viz ./AGENTS.md`.
- **GitHub Copilot:** soubor `.github/copilot-instructions.md` s odkazem na `AGENTS.md`.
- **Google Antigravity:** načítá `AGENTS.md` automaticky jako autoritativní ústavu projektu.

---

## 📄 Licence

Tento projekt je otevřený pro komunitu a hobby vývojáře pod licencí MIT. Používej, upravuj a šiř dle libosti!
