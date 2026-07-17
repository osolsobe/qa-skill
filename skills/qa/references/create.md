# Režim `create` — vygeneruj nový test z popisu

Cíl: z popisu („Maestro test na filtrování objednávek podle stavu") vytvořit validní test soubor(y), které dodrží konvence a **znovupoužijí** existující building blocks.

## Postup (společný)

1. **Urči stack** (viz SKILL.md Krok 0) a feature/doménu z popisu.
2. **Nejdřív hledej, co reusovat** — než cokoli napíšeš:
   - Maestro: `ls admin_mobile/Shoptet/.maestro/flows/` a `scripts/` → existuje login/navigace/data-collection flow, který sedí?
   - Cypress E2E: `cypress_tests/cypress/support/page_objects/` → existuje page object pro tuhle obrazovku?
   - Component: hledej selektor soubor a fixture pro danou komponentu.
3. **Načti relevantní rule doc** (zdroj pravdy — nedupluj sem jeho obsah).
4. **Vytvoř soubor(y)** podle stacku níže.
5. **Na konci nabídni `/qa run`** na ověření a `/qa review` před PR.

## Maestro

Zdroj pravdy: `.agents/rules/maestro_e2e_tests.md` — **načti ho a dodrž** (umístění, header, selektor priority, login flows, env pravidla, registrace do config.yaml). Nedupluju ho sem. Osobní poznatky navíc:

- **Filtering/sorting:** reusuj `flows/order_data_collection_flow.yaml` (sběr o0/o1/o2) + `scripts/filteringValidator.js` / `sortingValidator.js`; `dataSourceId` dohledej v existujících testech feature adresáře.
- **`when: visible` je viewport-based** — below-fold prvek čte jako neviditelný; gatuj na top-of-screen prvek + `scrollUntilVisible` (PR #39707).
- Hlídej počet `../` k flows/scripts podle zanoření testu (tabulka v rule docu).

## Cypress E2E (`cypress_tests/`)

Deleguj na skill **`st-archetype-cypress`** (kompletní postup tvorby) + konvence v `.claude/teams/qaa-team.md`. Setup dat přes DB helpery (`support/db/`) a API requesty, ne přes UI; před PR spusť `/st-qaa-review`.

## Cypress component test (`.cy.tsx`)

Zdroj pravdy: `.agents/rules/cypress_component_tests.md` — **načti ho a dodrž** (umístění dle projektu, `cy.mount()`, selektory, wrapper patterns, validační pokrytí, don'ts). Před psaním dohledej existující selektor soubor / fixture dané komponenty a rozšiř je místo zakládání nových.
