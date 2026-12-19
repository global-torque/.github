# Repository guide

## Ownership

This repository owns organization collaboration templates and reusable public-package CI workflows. It does not own application behavior, service infrastructure, or product workflows.

## Source map and contracts

Start at `README.md`; reusable workflow definitions and issue or pull-request templates live under `.github/`. Keep package workflows generic and parameterized for consuming repositories rather than encoding a service's business policy.

## Applicable skills

Before planning, implementation, testing, or review of CI workflow changes, load and apply the `devops-engineer` skill in your own session.

## Verification

The assigned check role is `devops-check`. No repository package test command is declared. Inspect the affected workflow and use an already-installed YAML or workflow validator when available; do not install tools or infer deployment behavior from workflow syntax.

## Agent responsibilities

Resolve agents and skills by ID through OpenCode discovery. Read references relative to the loaded skill's base directory.

| Step or responsibility | Agent source |
| --- | --- |
| Primary-owned steps and decisions | `primary`: [AGENTS.md](./AGENTS.md) |
| Research report required before complexity assessment | `scout` |
| Approved review remediation | `fixer` |
| Specialist review (optional) | `review` |
| Independent report synthesis | `review-consensus` |
| Repository verifications | `devops-check` |
| Execute required checks | `devops-check` |
| Review-fix verification only | `verify` |
| Test-value review | `test-value-review` |
