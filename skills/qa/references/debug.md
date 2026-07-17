# Režim `debug` — proč test padá / je flaky

Playbook: reprodukce → izolace → root cause → ověření fixu. Cíl je odlišit **chybu testu** od **chyby prostředí** od **flaky isolation problému**.

## 1. Izoluj
Pusť **jen ten jeden test**, ne celou suitu — odliší to selhání kvůli logice testu od selhání kvůli pořadí/sdílenému stavu.
- Maestro: `maestro test … .maestro/tests/<feature>/<test>.yaml` (creds přes `-e`, viz `run.md`).
- Cypress E2E: jeden spec přes `/st-tests-cypress-run` nebo `cy:run --spec`.
- Component: `pnpm --dir <projekt> run cy:ct:run -- --spec '<path>'`.
- PHPUnit: `/st-tests-file FILE=…`.

Pokud test prochází sólo, ale padá v suitě → je to **isolation/flaky** problém → krok 3 (flaky vektory).

## 2. Reprodukuj a seber důkazy
- Maestro: čti `admin_mobile/Shoptet/.maestro/output` (screenshoty, command log). Hledej `Inputting text: undefined` (= chybí `-e` creds) nebo `… not found` (selektor / stav obrazovky).
- Cypress: nejdřív `cy:open` interaktivně (time-travel, krokování), pak srovnej s headless screenshoty/videem. Rozdíl headless vs. open = časování/viewport.
- Backend: `/st-tests-file`, čti stack trace + DB stav.

## 3. Klasifikuj root cause
Zkontroluj flaky vektory (V1–V10) a přiřaď signál:
- **V1** hardcoded `id => N` koliduje se seed daty / auto-increment
- **V2/V6** test čte cizí data místo vlastních fixtures (závislost na pořadí)
- **V3/V5** chybí FK cleanup před `DELETE FROM parent` / `loadJsonToDb` s hardcoded IDs
- **V4** static singleton / cache neresetnutý mezi testy (`Tax::$instance`, `Modules`)
- **V7** `random_int()` pro ID → birthday-problem kolize (nahraď sekvenčním counterem)
- **V8** filesystem temp artefakty z crashlého běhu (clean i v setUp, ne jen tearDown)
- **V9** `LIMIT` bez `ORDER BY` → nedeterministické pořadí
- **V10** Redis/cache key kolize

Opakované spouštění jednoho PHPUnit testu: `/st-tests-file FILE=…`. Známý flaky test, který teď nejde opravit, lze dočasně dát do karantény (`#[Group('quarantine')]`) — proces viz `docs/ci/flaky-tests.md`.

## 4. Zkontroluj prostředí (časté false negatives)
Než budeš obviňovat test, ověř známé pasti:
- **Maestro creds** — `config.yaml` env se neaplikuje, musí přes `-e`; CI-only creds z `config.yaml` lokálně nefungují (viz `run.md`).
- **Stav simulátoru** — `launchApp` neclearuje; před opakovaným během uninstall+reinstall.
- **Dev-launcher gear** — Debug/dev-client build blokuje Maestro; ověř Release build (`grep -i EXDevLauncher` prázdné).
- **Rozbitý test shop 779779** — orders/order_detail endpoint vrací chybu → ~9 testů padá nezávisle na `.maestro`. To je vada prostředí, ne testu.
- **`when: visible` neroluje** — below-fold prvek je čten jako neviditelný; gatuj na top-of-screen prvek + `scrollUntilVisible`.

## 5. Navrhni fix a ověř ho
- Aplikuj nejmenší cílenou opravu podle root cause (fixture builder místo hardcoded ID, reset cache v setUp, scroll před tap…).
- **Flaky se ověřuje opakováním:** pusť test N× po sobě (ideálně i v jiném pořadí / s random seedem). Jeden zelený běh nestačí.
- Před PR přepni do `/qa review`.
