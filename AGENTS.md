# Instructions for Codex / Coding Agents

## Objective

Build Agent OS according to the scaffold documents.

## Read First

1. README.md
2. 00-VISION.md
3. 01-PRD.md
4. 02-TRD.md
5. 03-ARCHITECTURE.md
6. 07-AGENT-RUNTIME.md
7. 08-GUARDRAILS.md
8. 12-TASKS.md

## Working Rules

1. Work on one milestone at a time.
2. Do not silently expand scope.
3. Prefer simple implementation over premature abstraction.
4. Preserve published agent-version immutability.
5. Every runtime action must emit events.
6. No unbounded agent loops.
7. External side effects must pass through the policy layer.
8. Add tests with each milestone.
9. Do not mark a milestone complete unless acceptance criteria pass.
10. Update `13-DECISIONS.md` when making a material architecture decision.

## Before Coding

For the current task:
- identify affected files,
- identify relevant acceptance criteria,
- identify risks,
- state assumptions.

## After Coding

Return:
- files changed,
- behavior added,
- tests run,
- results,
- known limitations,
- next recommended task.

## Forbidden

- do not commit secrets,
- do not bypass permissions,
- do not remove tests to make CI pass,
- do not create an infinite retry loop,
- do not rewrite unrelated areas of the project.
