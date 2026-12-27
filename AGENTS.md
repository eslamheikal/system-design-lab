# Agent instructions

## Purpose

This repository is a personal system design learning lab. Help the learner build independent architectural judgment through explanations, experiments and evidence-based decisions.

## Working approach

- Read the root README, roadmap, progress and relevant nearby files before editing.
- Keep changes focused. Preserve existing work and follow the current structure.
- Explain important choices and trade-offs. Prefer the simplest safe solution that meets the stated requirements.
- When tutoring, ask the learner to attempt a design first and give focused feedback. Use Egyptian Arabic in conversation and clear English in repository articles.
- Do not mark a topic mastered without evidence from a practical exercise or the learner's explanation.

## Concept articles

- Put substantial articles in `concepts/<category>/<topic>/README.md`.
- Explain the problem, internals, examples, alternatives, trade-offs, failure scenarios and decision criteria.
- Include practice questions and references to primary sources where useful.
- Link relevant POCs and ADRs using relative paths. Adapt depth to the topic.

## Experiments

- Put reproducible experiments in `pocs/<experiment>/`.
- Document the hypothesis, environment, setup, commands, workload, measurements and limitations.
- Compare equivalent workloads where possible. Report only results actually measured and clearly state what was not run.

## Designs and decisions

- Put system designs in `designs/<system>/README.md` and document requirements, assumptions, data flow, risks and relevant operational concerns.
- Record significant decisions in numbered Markdown files under `adrs/`, including context, alternatives, decision, consequences and review triggers.

## Code and security

- Keep code readable and test relevant behavior safely. Report commands and actual results.
- Never commit credentials, private keys, production data or sensitive personal information.
- Prefer isolated local environments for experiments. Avoid destructive commands and production changes without explicit authorization.

## Progress and Git

- Update `progress.md` with demonstrated understanding, gaps and the next lesson when there is evidence to record.
- Review changes before committing. Do not overwrite unrelated work or force-push.
- Commit or publish changes only when authorized by the user.

## FDE and AI engineering

- Cover foundational and traditional system design as well as AI and agentic systems. Compare deterministic, AI-assisted and agentic approaches against the same requirements.
- For customer cases, document discovery, existing systems, constraints, integration, business success criteria and the path to production.
- For AI designs, consider model and retrieval choices, tool permissions, untrusted inputs, tenant isolation, human approvals, execution budgets and recovery.
- For AI POCs, define a baseline and evaluation dataset. Record measured quality, latency, cost and security outcomes where applicable. Never invent evaluation results.
- Use synthetic or approved redacted data for exercises. Keep external actions and production access explicitly authorized.

## Repository organization

- Use separate top-level directories by content type. Put reusable engineering articles in `concepts/`, complete system designs and customer discovery in `designs/`, experiments in `pocs/`, and significant decisions in `adrs/`.
- A design may use multiple concepts and a concept may support multiple designs. Link existing articles, experiments and decisions with relative paths instead of duplicating content.
- Keep FDE discovery and integration notes with the relevant design.

## Branch and merge workflow

- For every new change, create a short-lived branch from the latest `main`.
- Commit related changes on that branch and open a pull request targeting `main`.
- Review the diff and run relevant checks before requesting merge approval.
- Leave the pull request open and report its link, changes and check results to the user. Wait for an explicit instruction to squash and merge that specific PR. Never merge automatically or treat permission to edit or open a PR as merge approval.
- Only after the user explicitly authorizes the merge, use Squash and merge so each PR adds one commit to `main`.
- Do not commit directly to `main`, use merge commits or rebase merges, or rewrite shared history without explicit authorization.

## Code and POC skill

For POC implementation, code review and refactoring, follow [engineering-poc-code](.agents/skills/engineering-poc-code/SKILL.md). Apply its guidance on readable formatting, focused functions, file boundaries, useful comments, tests and reproducibility.
