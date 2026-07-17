# Režim `run` — postav a spusť testy lokálně

Ověřené recepty (hlavně Maestro, který nemá make target). Cypress E2E deleguj na repo skilly.

## Maestro — lokální build na iOS simulátoru

### ⚠️ Co NEdělat
- **`expo run:ios --configuration Release` lokálně NEbuildí.** `app.config.ts` má `buildCacheProvider: 'eas'` → Expo SDK 55 při shodě fingerprintu **stáhne cached dev-client build z EAS** (otevře `shoptet://expo-development-client/…`), který má dev-launcher gear blokující Maestro.
- **`eas build --profile e2e-test --local` vyžaduje `fastlane`** (`spawn fastlane ENOENT`) — typicky nenainstalovaný.

### ✅ Funkční recept — přímý `xcodebuild` Release
Pody jsou prebuilt v `ios/` (jinak jednorázově `pod install`).

```bash
cd admin_mobile/Shoptet
UDID=$(xcrun simctl list devices booted | grep -oE '[0-9A-F-]{36}' | head -1)   # booted simulátor
SENTRY_DISABLE_AUTO_UPLOAD=true SENTRY_ALLOW_FAILURE=true \
xcodebuild -workspace ios/Shoptet.xcworkspace -scheme Shoptet \
  -configuration Release -sdk iphonesimulator \
  -destination 'platform=iOS Simulator,id=<UDID>' \
  -derivedDataPath ios/build \
  CODE_SIGNING_ALLOWED=YES CODE_SIGNING_REQUIRED=NO CODE_SIGN_IDENTITY="-" \
  build
# .app: ios/build/Build/Products/Release-iphonesimulator/Shoptet.app
xcrun simctl uninstall <UDID> com.shoptet.admin
xcrun simctl install   <UDID> ios/build/Build/Products/Release-iphonesimulator/Shoptet.app
```

**Proč ty flagy:**
- `SENTRY_DISABLE_AUTO_UPLOAD=true` — bez něj „Upload Debug Symbols to Sentry" build phase shodí build (`Auth token is required`); sentry-cli neumí načíst `.env`, musí přes env proces.
- **`CODE_SIGN_IDENTITY="-"` (ad-hoc podpis) je KRITICKÝ.** S `CODE_SIGNING_ALLOWED=NO` se nepřilepí entitlements → `expo-secure-store` spadne („Požadované oprávnění není k dispozici") a **login selže** (chybí keychain-access-groups entitlement). Ad-hoc podpis entitlements aplikuje a login funguje i na simulátoru.
- Ověř, že build je Release (žádný dev-launcher gear): `ls Shoptet.app | grep -i EXDevLauncher` → prázdné.

### Reset stavu simulátoru před plnou suitou
Maestro `launchApp` **neclearuje** stav (saved credentials, onboarding, stale screeny). Druhý běh v řadě pak padá, protože app není na welcome screen. Před plnou suitou:
```bash
xcrun simctl uninstall booted com.shoptet.admin
# + reinstall .app (viz výše)
```

### Spuštění suity / jednoho testu
**Credentials VŽDY přes `-e`** — `config.yaml` `env:` se neaplikuje (ani při běhu celého adresáře); `${TEST_EMAIL}` zůstane `undefined` a login projde naprázdno → kaskáda `credentials-item.* not found`. (Ověřeno na Maestro 2.1.0; po upgradu Maestra revalidovat.)

```bash
maestro test \
  -e TEST_SHOP_URL='779779.myshoptet.com.test' \
  -e TEST_EMAIL='<lokální dev admin email>' \
  -e TEST_PASSWORD='<lokální dev admin heslo>' \
  .maestro                                  # celá suita
# nebo jeden test:
#  .maestro/tests/<feature>/<test>.yaml
```

- **Správné lokální creds:** lokální dev default admin účet proti docker backendu (ne produkční!) — konkrétní hodnoty viz interní dokumentace / kolega z Admin Mobile týmu. Creds z `config.yaml` jsou **CI-only** a lokálně NEfungují (`.test` URL routuje přes dev.ts na docker dev backend).
- `pnpm test:e2e:local` (jen `-e TEST_SHOP_URL`) lokálně **selže na loginu** — nechá config.yaml creds. Nepoužívej lokálně.
- **Pozor na false negatives:** orders/order_detail testy padají kvůli rozbitému endpointu test shopu 779779 — to je vada prostředí, ne testu. Neplést s chybou nově vytvořeného testu.
- Device skript (`:device`): `TEST_SHOP_URL` **bez** `.test` suffixu, jinak app crashne na chybějícím `EXPO_PUBLIC_LOCAL_IP`.

## Maestro — CI (EAS)

- **Env injection do flow:** proměnné předávej jako `env` na úrovni EAS jobu (ne pod `params`) a s prefixem `MAESTRO_` — jinak se do Maestro flow nedostanou. `config.yaml` `env:` Maestro v CI ignoruje stejně jako lokálně. (Fix login creds: commit afc55602f90, větev 33122.)
- **Monorepo past:** projekt je v root pnpm workspace → EAS build vyžaduje `EAS_PROJECT_ROOT`, jinak PREPARE_PROJECT padá na „package.json not found" (#37152). Není to verzí EAS CLI.
- **Tagy:** `type: maestro` job podporuje `include_tags`/`exclude_tags`; `deep_linking` testy jsou vyloučené na iOS workflow (flaky EAS simulátor) — kontext viz `.maestro/README.md`, CI sekce.
- **Logy:** EAS logy jsou brotli-komprimované — dekóduj přes node (`zlib.brotliDecompressSync`), ne přímo curl/less.
- **Android:** běží stejným mechanismem jako EAS job; deep_linking suite na Androidu ověřená zeleně (PR #40396).

## Cypress E2E
Deleguj na **`/st-tests-cypress-run`** (infer template + spec path, podporuje classic/samba/disco/multi…).

## Cypress component testy
```bash
pnpm --dir admin_mobile/cash_register run cy:ct:run         # cash_register
pnpm --dir design-system/ui/react      run cy:run           # design-system
# jeden spec:
pnpm --dir admin_mobile/cash_register run cy:ct:run -- --spec 'cypress/components/Form/FormTextField.cy.tsx'
# interaktivně:
pnpm --dir <projekt> run cy:open
```
