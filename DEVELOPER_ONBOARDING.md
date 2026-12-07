# Developer onboarding: catecash-launchpad

## Start here

This repository contains the cate-20 launchpad design drafts. Start with [README](README.md) for the current behavior and operating instructions. Read any local `AGENTS.md`, `CONTRIBUTING.md`, `CODEX.md`, and security guidance before changing code. This workspace contains independent Git repositories; run Git commands inside this repository.

Read [README](README.md) and the architecture and node change plans in `docs/`. Track unresolved questions next to each proposal.

## Shared development workflow

Follow the [Catecash development workflow](https://github.com/catecash/.github/blob/main/docs/DEVELOPMENT_WORKFLOW.md) for project item selection, solution and step planning, parallel work, verification, pushes, and status updates. Apply the repository-specific checks and release instructions below.

## Local verification

Review the draft against node consensus rules and the token relay model; attach concrete transaction examples for rule changes.

## Naming conventions

Use descriptive `kebab-case.md` names for new design files, matching `docs/`. Define a term once and use the same term and units throughout. Give each proposed rule an example and a failure case. Record unresolved decisions and activation assumptions next to the proposal.

## Review and release

Keep proposed wrapper, token relay, and node validation rules distinct. Record activation and migration requirements before implementation.
