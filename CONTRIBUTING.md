# Contributing to ARA 2975 — Host · Breakfast

Thank you for helping improve this local-first, trilingual (EN/PT/ES) breakfast Host agent. Small, focused changes are welcome: clearer hosting timelines, better allergy and dietary prompts, kinder guest-welcome wording, and fixes that keep the morning calm.

## Ground rules
- Local-first always: no accounts, no tracking, no network calls for user notes. Anything typed stays on the device unless the user explicitly exports it.
- i18n parity: every user-facing string must exist in English, Portuguese (pt-BR), and Spanish (es) with the same meaning. When you add or change text in one language, update the other two in the same pull request, and keep `README.md`, `README.pt-BR.md`, and `README.es.md` in step.
- Accessibility: keep sufficient contrast, visible focus, keyboard-friendly controls, and labels that make sense to a screen reader at a busy breakfast table.
- Keep it dependency-free: plain HTML, CSS, and JavaScript in `index.html`, so the page works offline by simply opening the file.

## Before you open a pull request
- Run the test suite: `node tests/run.mjs` (Node 20, same as CI). All checks must pass.
- Open `index.html` locally and try the flow in all three languages, including a guest with an allergy and a late riser.
- Describe what changed, why, and how you tested it. Screenshots help for visual changes.
- One topic per pull request; avoid reformatting unrelated lines.

## Ideas that fit this role
Guest-list and seating helpers, shopping quantities per person, coffee/tea timing calculators, labelled-dish printouts, and gentle reminders for the night-before preparation. Ideas that need a server or send data away do not fit the local-first promise.

## Reporting problems
Open an issue with the browser, language, steps to reproduce, and what you expected at the table versus what happened. Never include private guest details in an issue.
