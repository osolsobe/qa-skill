# qa-skill

Personal QA companion skill (`/qa`) for test automation in the Shoptet `cms4` monorepo. Covers three test stacks:

- **Maestro** — Admin mobile app E2E (`admin_mobile/Shoptet/.maestro`)
- **Cypress E2E** — `cypress_tests/`
- **Cypress component tests** — cash_register, design-system

The skill delegates to existing cms4 repo tooling (`st-archetype-cypress`, `/st-qaa-review`, `/st-tests-*`) where it exists and fills the gaps (mainly Maestro local build/run and debugging). It never duplicates repo rule docs — it points to them as the source of truth, so it is only useful when working **inside the cms4 repo**.

## Modes

| Mode | What it does |
|---|---|
| `analyze` | Test analysis + test plan + detailed test cases from a feature spec |
| `create` | Generate a new test from a description |
| `run` | Build / run tests locally |
| `debug` | Find out why a test fails or is flaky |
| `review` | Self-review of test changes before opening a PR |

## Install

Requires the [skills](https://www.npmjs.com/package/skills) CLI (agentskills.io standard):

```bash
npx skills add osolsobe/qa-skill
```

Run it in the directory where you want the skill installed (e.g. your cms4 checkout, or globally per your setup). To update later, re-run the same command.

## Usage

```
/qa <analyze|create|run|debug|review> <spec / description / path / error message>
```

Examples:

```
/qa analyze <paste feature spec>
/qa create Maestro test for order detail navigation
/qa run .maestro/tests/orders/
/qa debug login_flow fails with "credentials-item.* not found"
/qa review
```

## Notes

- Skill content is in Czech (target audience: Shoptet QA engineers).
- No credentials are included; local dev credentials are referenced as placeholders — ask your team or check internal docs.
