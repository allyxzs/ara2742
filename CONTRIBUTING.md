# Contributing to ARA 2742 — Wildlife Chronicler · Butterflies

Thank you for improving this local-first, trilingual butterfly chronicle agent.

## Ground rules
- **Local-first:** no accounts, trackers, remote fonts or network calls for core features. Chronicle notes stay in the browser until exported.
- **i18n parity:** every user-facing string must exist in English, Português (pt-BR) and Español. Update all three READMEs together when behaviour changes.
- **Chronicle integrity:** preserve dates, sources, consent, corrections and identification uncertainty; never silently rewrite an earlier entry.
- **Wildlife ethics:** do not encourage baiting, handling or chasing butterflies, or publishing precise rare-species or private locations.
- **Accessibility:** visible keyboard focus, explicit labels and sufficient contrast in all languages.

## Development
Open `index.html` directly — no build step. Keep the page self-contained and dependency-free.

## Tests
Run before every pull request:

```sh
node tests/run.mjs
```

Update `tests/run.mjs` when structure, language keys or required files change. CI runs the same command.

## Pull requests
State the chronicle workflow changed, languages verified, test output, and effect on exported records. Prefer small focused commits.

## Português
Mantenha local-first, paridade EN/PT/ES, integridade da crônica e execute `node tests/run.mjs` antes de enviar.

## Español
Mantenga local-first, paridad EN/PT/ES, integridad de la crónica y ejecute `node tests/run.mjs` antes de enviar.
