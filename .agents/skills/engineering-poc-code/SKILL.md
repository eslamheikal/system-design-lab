---
name: engineering-poc-code
description: Write, review and refactor readable code for system design POCs, learning exercises and benchmarks. Use when implementing or reviewing POC code, tests, scripts or small services in this repository.
---

# Engineering POC code

## Workflow

1. Read AGENTS.md and the relevant experiment README. Inspect existing code, language conventions and tooling.
2. Define the hypothesis and smallest useful implementation. Keep scope focused on the experiment.
3. Implement clear responsibilities and add tests for the important behavior.
4. Run available formatting, linting and tests. Report actual commands and results, including failures or checks not run.
5. Document setup, execution, measurements and limitations in the POC README.

## Readability

- Use descriptive names for modules, functions, methods, variables and test cases.
- Apply the language's formatter and indentation conventions. Separate logical blocks with blank lines and use consistent spacing around operators and after punctuation where appropriate.
- Keep functions focused on one responsibility. Extract meaningful functions or classes when they make control flow clearer.
- Split code into files by responsibility as complexity grows. Keep a small experiment small and avoid unnecessary abstractions.
- Prefer straightforward control flow and explicit inputs and outputs.
- Add concise comments explaining intent, constraints, non-obvious decisions and workarounds. Use docstrings for public interfaces where idiomatic. Avoid comments that repeat the code.
- Keep configuration, business logic, data access and experiment entry points separate when their complexity warrants it.

## POC quality

- Make experiments reproducible with pinned dependencies where practical, example configuration and commands.
- Use synthetic data and local or isolated environments. Never commit secrets or production data.
- Handle relevant errors and clean up resources. Document known limitations and shortcuts.
- Measure the stated hypothesis with a defined workload and baseline where applicable. Never invent results.
- For AI POCs, record model and prompt versions, evaluation data, quality, latency, cost and relevant security tests.

## Review

- Check naming, spacing, file boundaries, comments, tests, security and reproducibility.
- Explain important trade-offs and keep unrelated refactoring out of the change.
