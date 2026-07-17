---
name: qa
description: "Osobní QA companion pro test automatizaci Shoptet (Maestro, Cypress E2E, Cypress component). Použij pro: test analýzu + test plán z zadání featury, vytvoření nového testu z popisu, lokální build/run testů, debug padajícího/flaky testu, self-review před PR. Režim: analyze | create | run | debug | review."
user-invocable: true
argument-hint: "[analyze|create|run|debug|review] [zadání / popis / cesta / chyba]"
---

# QA companion (`/qa`)

Osobní průvodce celým testovacím cyklem napříč třemi stacky tohoto repa:
**Maestro** (mobilní admin app), **Cypress E2E** (`cypress_tests/`) a **Cypress component testy** (cash_register, design-system).

Tenhle skill **deleguje** na existující repo nástroje tam, kde jsou, a **dovyplňuje mezery** (hlavně Maestro, který žádný skill ani make target nemá, a lokální debugging). Nikdy neduplikuj pravidla z rule docs — odkazuj na zdroj pravdy.

- `$ARGUMENTS` — první slovo je režim (`analyze` | `create` | `run` | `debug` | `review`), zbytek je zadání / popis / cesta / chybová hláška. (`scaffold` ber jako alias pro `create` — zpětná kompatibilita.)

## Krok 0 — povinné na začátku každého běhu

1. Zkontroluj a načti `./CLAUDE.local.md` a `./AGENTS.local.md` (pokud existují) a respektuj jejich override.
2. Urči **režim** z prvního slova `$ARGUMENTS`.
3. Urči **stack** z cesty/popisu:
   - `admin_mobile/Shoptet/.maestro` nebo zmínka „Maestro" → **Maestro**
   - `cypress_tests/` nebo „E2E" → **Cypress E2E**
   - `*.cy.tsx`, `cash_register`, `design-system/ui/react` → **Cypress component test**
   - PHPUnit/`tests/phpunit` → backend test (deleguj na `/st-tests-*`; flaky vektory viz `references/debug.md`)

Pokud `$ARGUMENTS` je prázdné nebo nejasné: spusť `git status --short` + `git diff --name-only`, odhadni nejpravděpodobnější režim a stack z rozpracovaných souborů a **zeptej se uživatele přes AskUserQuestion** na režim, než budeš pokračovat.

## Krok 1 — dispatch podle režimu

| Když chci… | Režim | Načti |
|---|---|---|
| Vypracovat test analýzu + test plán + detailní test casy z zadání | `analyze` | `references/analyze.md` |
| Vygenerovat nový test z popisu | `create` | `references/create.md` |
| Postavit / spustit testy lokálně | `run` | `references/run.md` |
| Najít, proč test padá / je flaky | `debug` | `references/debug.md` |
| Projet rozpracované testy před PR | `review` | `references/self-review.md` |

Načti **jen** ten jeden reference soubor pro zvolený režim (drží to kontext malý) a řiď se jím. Když práce přejde do dalšího režimu (např. po `create` chci `run`), načti další reference soubor až tehdy.

## Zásady (platí ve všech režimech)

- **Nedupluj, deleguj.** Existující nástroje: `st-archetype-cypress` (tvorba Cypress E2E), `/st-qaa-review` (review test změn), `/st-tests-cypress-run`, `/st-tests-*` (spouštění backendu).
- **Zdroj pravdy pro konvence** jsou rule docs v repu — vždy na ně odkazuj, nekopíruj je:
  `.agents/rules/maestro_e2e_tests.md`, `.agents/rules/cypress_component_tests.md`, `.claude/teams/qaa-team.md`. Quarantine proces pro flaky PHPUnit: `docs/ci/flaky-tests.md`.
- **Reusuj building blocks**, nepiš znovu: Maestro `flows/` a `scripts/`; Cypress `support/page_objects/` a `support/db/`.
- **Žádné hardcoded credentials** v test/flow souborech — pouze `${VAR}`. Lokální běh viz `references/run.md`.
