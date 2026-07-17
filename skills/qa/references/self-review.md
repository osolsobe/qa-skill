# Režim `review` — self-review rozpracovaných testů před PR

Osobní nadstavba před lidským review. Hlavně **deleguj** na repo nástroje, pak přidej rychlý vlastní průchod.

## 1. Zjisti, co se mění
```bash
git diff --name-only origin/master...HEAD    # nebo proti aktuální base
git status --short
```
Zúžit na test soubory (`.maestro/`, `cypress_tests/`, `*.cy.tsx`, `tests/phpunit/`).

## 2. Deleguj na existující guardraily
- **`/st-qaa-review`** — pro Cypress/Maestro změny: mapuje doménu → rule doc a kontroluje hygienu (naming, selektory, hooky, data cleanup, MR/CI/TC). Spusť vždy, když měním testy.
- **PHPUnit integrační testy** — projdi flaky vektory V1–V10 (checklist v `references/debug.md`, krok 3): hardcoded IDs, FK cleanup, shared state, static cache. Před pushem.

## 3. Rychlý vlastní checklist
Napříč stacky:
- [ ] Žádné `it.only` / `describe.only` / `.skip` zapomenuté v kódu.
- [ ] Žádné `console.log` / `debugger`.
- [ ] Žádné hardcoded credentials — jen `${VAR}` (Maestro) / DB+API setup (Cypress).
- [ ] `snake_case` názvy souborů (Maestro), TC čísla u `it(…)` (Cypress).

Maestro specifické:
- [ ] Každý `runScript` následován `assertTrue` na `output.*`.
- [ ] Žádné inline login kroky — `runFlow` na `login_flow.yaml` / `repeated_login_flow.yaml` (výjimka: testy chybového loginu).
- [ ] Správný počet `../` v cestách k flows/scripts dle zanoření.
- [ ] `scrollUntilVisible` před tapem na below-fold prvek.

Cypress specifické:
- [ ] Pouze `before`/`beforeEach` hooky, žádný `after`/`afterEach`.
- [ ] Selektory `data-testid` / ARIA, ne CSS class (kde to jde).
- [ ] Component test: `cy.mount()` (ne bare `mount()`), žádný `cy.intercept`.

## 4. Výstup
Konsolidovaný nález: co našel `/st-qaa-review`, flaky vektory V1–V10 + výsledek vlastního checklistu, seřazené podle závažnosti (blocker → nice-to-have). Pokud čisté, řekni to jasně a navrhni push / PR.
