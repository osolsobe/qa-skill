# Režim `analyze` — test analýza + test plán z zadání

Cíl: ze zadání featury vypracovat **test analýzu** (rozpad na testovatelné požadavky), **edge case analýzu**, **prioritizovaný test plán** a **detailní test casy** (prerekvizity + kroky + očekávané výsledky). Výstup publikuj jako **Artifact** (sdílitelná stránka), do chatu jen souhrn + URL.

Pozn.: v tomto režimu nemusí být stack (Maestro/Cypress/…) známý předem — určuje se až v test plánu (Krok 5). Detekci stacku ze SKILL.md Krok 0 tady přeskoč, pokud z argumentu neplyne.

## Krok 1 — Získej zadání

Podle tvaru argumentu (za slovem `analyze`):

- **GitHub issue/PR** (číslo `#123`, URL, nebo `owner/repo#123`) → `gh issue view <n> --comments` / `gh pr view <n> --comments` (u PR i `gh pr diff` pro kontext rozsahu).
- **Jira klíč** (`ABC-123`) nebo **Confluence URL** → Atlassian MCP: načti nástroje přes `ToolSearch("+atlassian")`. Pokud jsou dostupné jen `authenticate` nástroje, vyzvi uživatele k autentizaci a mezitím ho požádej o vložení textu zadání.
- **Jinak** → text argumentu je zadání samotné.

**Projdi odkazy v zadání** (linked PRs, související issues, design, dokumentace) a relevantní načti: GitHub přes `gh`, Jira/Confluence přes Atlassian MCP, web přes WebFetch, obrázky načti a prohlédni. U nedostupných zdrojů (video, neautentizovaný nástroj) explicitně uveď v analýze, že zůstaly neprozkoumané.

Když je zadání chudé (chybí cíl, role, rozsah), doptej se přes **AskUserQuestion**: cíl featury, dotčené uživatelské role, co je explicitně out-of-scope, existuje-li už implementace/PR.

## Krok 2 — Prozkoumej implementaci (pokud existuje / vzniká)

Spusť **Explore agenta** (medium) s úkolem dohledat k featuře:

- dotčené packages: `cms/packages/…`, `admin/react/…`, `admin_mobile/…`, `api/…`
- Contracts (Commands/Queries/DTO/Enum) v `cms/packages/Contracts/`
- validace na trust boundaries, feature flagy, DB migrace v `migrations/`
- existující testy k doméně (PHPUnit, Cypress, Maestro) — co už je pokryté

Z kódu odvoď edge casy, které v zadání nejsou: limity polí, enum stavy, chybové větve, oprávnění. Zohledni **Shoptet specifika**:

- multi-tenant per-project silo — data izolace mezi shopy (viz skill `st-archetype-multitenancy-db`)
- lokalizace / multishop / sales channels
- peníze: decimal, nikdy float porovnání
- oprávnění admin uživatelů (role, sekce)

Pokud featura v repu ještě neexistuje, krok přeskoč a pracuj jen ze zadání — v analýze to explicitně uveď.

## Krok 3 — Test analýza

- Rozpad zadání na **testovatelné požadavky/AC**, očíslované (`R1`, `R2`, …) — každý scénář v plánu se na ně mapuje.
- Explicitně vyjmenuj **předpoklady** a **otevřené otázky** (co zadání neříká). Neasertuj neověřené — u každého tvrzení rozlišuj: ze zadání / z kódu / domněnka.

## Krok 4 — Edge case analýza

Projdi systematicky techniky (vynech jen ty, které na featuru nesedí):

- boundary values, equivalence classes
- stavové přechody (enum stavy, workflow)
- negativní scénáře (nevalidní vstup, chybějící oprávnění, neexistující entita)
- souběžnost / idempotence (double-submit, race na stejné entitě)
- prázdná / maximální data (0 položek, limity, dlouhé řetězce, diakritika)
- práva a role
- i18n / měny / časové zóny
- zpětná kompatibilita API kontraktů — u `AdminApi` endpointů připomeň pravidlo synchronizace `admin_mobile/Shoptet/admin-api.http`

Každý edge case: **popis + očekávané chování + zdroj** (zadání / kód / domněnka).

## Krok 5 — Test plán

Tabulka scénářů:

| ID | Scénář | Požadavek | Priorita | Typ | Stack |
|---|---|---|---|---|---|
| TP-1 | … | R1 | P1 | funkční / regresní / negativní | Maestro / Cypress E2E / Cypress component / PHPUnit / manuál |

- **Priorita:** P1 = kritická cesta / peníze / data loss, P2 = běžná funkčnost, P3 = kosmetika/nice-to-have.
- **Stack** podle mapování ze SKILL.md Krok 0; business logika → PHPUnit, admin UI flow → Cypress E2E, mobilní admin → Maestro, izolovaná React komponenta → component test.
- Doporuč, **co automatizovat vs. manuál** (jednorázové/vizuální → manuál).
- Uveď **prerekvizity dat**: test shop (779779), DB seed, potřebné entity.

## Krok 6 — Detailní test casy

Rozepiš scénáře z plánu do klasického TC formátu. Default: **P1 a P2 detailně, P3 jen řádek v tabulce** (u malé featury klidně všechny; když uživatel řekne jinak, respektuj to).

Formát každého test casu (ID navazuje na plán — `TC-1` rozepisuje `TP-1`):

```
### TC-1: <název scénáře>          (pokrývá R1, priorita P1, stack: Maestro)
Prerekvizity: stav systému, data (konkrétní entity/hodnoty), role uživatele
Kroky:
1. <akce uživatele/systému>
2. …
Očekávaný výsledek: <ověřitelné chování — co přesně a kde se má stát>
```

- **Kroky konkrétní a reprodukovatelné** — obrazovka/endpoint, vstupní hodnoty (včetně hraničních z Kroku 4), ne „otestuj filtr".
- **Očekávaný výsledek ověřitelný** — co asertovat (text, stav entity, response), ne „funguje správně".
- U kroků/výsledků odvozených z domněnky (ne ze zadání/kódu) to označ — stejná disciplína jako v Kroku 3.
- Negativní scénáře: uveď i očekávanou chybovou hlášku / HTTP status, pokud je známá.

## Krok 7 — Výstup jako Artifact

1. Načti skill `artifact-design`.
2. HTML zapiš do scratchpadu, publikuj přes Artifact tool — `<title>` = název featury, favicon `🧪` (stabilní napříč redeployi), description jednou větou.
3. Sekce stránky: **Zadání** (souhrn + odkaz na zdroj — issue/Jira URL), **Požadavky**, **Edge casy**, **Test plán** (tabulka), **Test casy** (detailní, sbalitelné po jednom), **Otevřené otázky**.
4. Do chatu jen krátký souhrn (počet požadavků / edge casů / scénářů, P1 highlights) + URL artifactu.
5. Artifact je default-private — pokud má plán žít u featury, nabídni navíc uložení jako Markdown (komentář do GitHub issue / Jira, nebo soubor v repu dle domluvy se zadavatelem).

## Krok 8 — Návaznost

Nabídni `/qa create <scénář>` pro P1 scénáře automatizačních stacků (Maestro / Cypress) — detailní TC z Kroku 6 je pak přímý vstup create. Otevřené otázky doporuč vyjasnit se zadavatelem, než se scénáře automatizují.
