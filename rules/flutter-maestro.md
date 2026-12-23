---
description: "Opt-in Maestro QA flows for Flutter: when a UI change must be verified on a device, and when to skip it."
trigger: glob
globs: "**/lib/ui/**/*.dart, **/lib/core/widgets/**/*.dart, **/lib/core/router/**/*.dart, **/lib/shared/cubits/**/*.dart, **/lib/features/**/presentation/cubit/**/*.dart, **/.maestro/**"
---

# Flutter Maestro QA

This rule says when Maestro applies. The skill `flutter-add-maestro-test` is the workflow. It adds to the Flutter Architecture rule and replaces none of it, and it does not replace widget or Cubit tests.

## Before using Maestro

All three must be true. Check them in this order and stop at the first that fails.

1. **The project opted in.** `AGENTS.md` has the line `Maestro: enabled`, or the project has a `.maestro/` folder and `AGENTS.md` does not say `Maestro: disabled`. A request to use Maestro is also an opt-in: record `Maestro: enabled` in `AGENTS.md`. Otherwise do nothing and do not ask.
2. **The change affects what the user sees or does.** A new screen or journey, or a change to controls, fields, texts, navigation, or visible states such as loading, error, and empty. Skip comments, formatting, imports, renames, refactors with the same behavior, and changes only in `domain/` or `data/`.
3. **Maestro is installed.** The Maestro MCP tools are available, or `command -v maestro` finds the CLI. If it is not, say so in one line and continue without it. Do not install it unless asked.

## When it applies

- A new screen or journey gets a flow written from the acceptance criteria.
- A change to an existing screen runs the flows that cover it. Edit a flow only when the expected behavior changed.
- Give each element a flow touches a `Semantics(identifier: ...)`. Maestro cannot see a `Key`.
- Never make a flow pass by deleting a step or an assertion, adding `optional: true`, loosening a matcher, or adding `retry`. If the requirement changed, change the flow and say what changed.
- Run flows against a development environment, never production.
- Without a booted device, or when a flow could not run, report it as not run. Never report it as passed.
