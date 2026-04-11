# Project Guidelines

## Purpose

This repository is a workshop and demo environment for showing how Azure Copilot and GitHub Copilot improve deployment, operations, resilience analysis, and delivery workflows around an AKS-hosted retail-style application.

Favor changes that keep the repository easy to demo, easy to explain, and reproducible for workshop attendees.

## Repo Structure

- Application services live under `src/`.
- Azure Developer CLI orchestration is defined in `azure.yaml`.
- Infrastructure-as-code assets live under `infra/bicep/` and `infra/terraform/`.
- Kubernetes packaging and manifests live under `charts/`, `kustomize/`, and `sample-manifests/`.
- End-to-end and traffic tests live under `tests/`.
- Presenter and workshop materials live under `session-delivery-resources/`, `lab/`, and `docs/`.

## Change Strategy

- Keep changes focused and avoid unnecessary refactoring in this mixed demo repository.
- Preserve the repo's end-to-end story: deployment, operations, resilience, and CI/CD improvement.
- Reuse existing workshop, lab, and session-delivery content before inventing parallel documentation.
- If a change affects deployment or operational behavior, call out any related assets that may also need updates across `azure.yaml`, infrastructure files, Helm charts, manifests, tests, or demo documentation.

## Documentation

- Keep documentation concise and task-oriented.
- For presenter-facing materials, store new assets under `session-delivery-resources/` unless the user explicitly requests a different location.
- When creating demo scripts, talk tracks, speaker notes, or workshop summaries, follow the rules in `.github/instructions/demo-delivery.instructions.md`.

## Build and Test

- Use `azure.yaml` as the main reference for deployment orchestration.
- Use `tests/README.md` as the reference for Playwright test structure and commands.
- When changing testable behavior, prefer validating with the smallest relevant test scope instead of running every test by default.

## Conventions

- Prefer concise explanations that help a presenter, operator, or workshop attendee understand what matters quickly.
- Keep infrastructure and operational examples aligned with Azure Copilot, GitHub Copilot, AKS, and Azure Developer CLI usage already present in the repo.
- Link to existing documentation rather than duplicating large blocks of repo guidance.
