# Contributing to ARA 3048 — Myth Chronicler

Thank you for helping keep this island's mythology alive. ARA 3048 is part of the Imaginary Islands series: a local-first, trilingual (EN/PT/ES) dreams & fantasy agent in a single `index.html`.

## Ground rules

- **Local-first, always.** No accounts, no tracking, no remote models, no network calls at runtime. If a feature needs a server, it belongs in a different project.
- **i18n parity.** Every user-facing string exists in English, Portuguese, and Spanish. A new divine epithet, taboo prompt, or festival name lands in all three languages in the same pull request — a missing label is a bug.
- **One file.** The agent ships as a single `index.html` that works offline. Keep it that way; split only the docs, examples, and tests.
- **Mythic craft.** Myths explain something real, gods want something specific, and rival versions of the same origin are a feature. Prefer rituals people repeat over doctrines they recite.

## Before you open a pull request

1. Run the tests: `node tests/run.mjs` — they must pass.
2. Open `index.html` locally and try your change in EN, PT, and ES.
3. Check that saved chronicles still load after your change.
4. Keep commits small and messages imperative ("Add harbor-version prompt", not "stuff").

## Issues

Report parity gaps, broken saves, and accessibility problems with the browser and language you used. Myth suggestions are welcome: bring the natural fact to explain and the taboo it creates.

## Style

Plain, warm, specific language. No lorem ipsum, no placeholder gods. If a deity could be swapped for another without changing the myth, rewrite the deity.
