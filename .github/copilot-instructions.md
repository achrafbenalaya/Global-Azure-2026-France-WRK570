# Project Guidelines

## Purpose

This repository is a workshop and demo environment for showing how Azure Copilot and GitHub Copilot improve deployment, operations, resilience analysis, and delivery workflows around an AKS-hosted retail-style application.

Favor changes that keep the repository easy to demo, easy to explain, and reproducible for workshop attendees.

Treat this as a combined demo + workshop repo. Prefer changes that preserve lab flow and presenter narratives.

## Repo Structure

- Application services live under `src/` (`store-front`, `store-admin`, `order-service`, `product-service`, `makeline-service`, `virtual-customer`, `virtual-worker`, `ai-service`).
- Azure Developer CLI orchestration is defined in `azure.yaml`.
- Infrastructure-as-code assets live under `infra/bicep/` and `infra/terraform/`.
- Kubernetes packaging and manifests live under `charts/`, `kustomize/`, and `sample-manifests/`.
- End-to-end and traffic tests live under `tests/`.
- Presenter and workshop materials live under `session-delivery-resources/`, `lab/`, and `docs/`.
- Deployment hooks live under `azd-hooks/` and can change generated deployment values.

## Change Strategy

- Keep changes focused and avoid unnecessary refactoring in this mixed demo repository.
- Preserve the repo's end-to-end story: deployment, operations, resilience, and CI/CD improvement.
- Reuse existing workshop, lab, and session-delivery content before inventing parallel documentation.
- If a change affects deployment or operational behavior, call out any related assets that may also need updates across `azure.yaml`, `azd-hooks/`, infrastructure files, Helm charts, manifests, tests, or demo documentation.
- When modifying charts or service wiring, verify `azd-hooks/predeploy.*` behavior because it generates `charts/aks-store-demo/custom-values.yaml` consumed during deployment.

## Documentation

- Keep documentation concise and task-oriented.
- For presenter-facing materials, store new assets under `session-delivery-resources/` unless the user explicitly requests a different location.
- When creating demo scripts, talk tracks, speaker notes, or workshop summaries, follow the rules in `.github/instructions/demo-delivery.instructions.md`.
- Link to existing docs instead of duplicating content:
  - `README.MD` and `README_AKS_STORE_DEMO.md` for architecture and scenario framing
  - `docs/azd.md` for deployment prerequisites, environment variables, and validation
  - `tests/README.md` and `tests/TEST_CONFIG.md` for test execution and configuration model
  - `infra/bicep/README.md` for PSRule validation guidance
  - `lab/LAB_GUIDE.md` and `session-delivery-resources/readme.md` for workshop flow and timing

## Build and Test

- Use `azure.yaml` as the main reference for deployment orchestration.
- Use `tests/README.md` as the reference for Playwright test structure and commands.
- Prefer smallest-scope validation first:
  - `npm run test:store-front:basic`
  - `npm run test:store-admin:basic`
  - Use broader suites (`test:*:comprehensive`, `test:traffic:*`, or `npm run test`) only when needed.
- Common deployment commands to prefer:
  - `azd up` for end-to-end provisioning/deployment
  - `azd down --force --purge` for cleanup
- If touching infra validation paths, reference `infra/bicep/README.md` for PSRule commands.

## Conventions

- Prefer concise explanations that help a presenter, operator, or workshop attendee understand what matters quickly.
- Keep infrastructure and operational examples aligned with Azure Copilot, GitHub Copilot, AKS, and Azure Developer CLI usage already present in the repo.
- Link to existing documentation rather than duplicating large blocks of repo guidance.
- Keep guidance implementation-first: specify exact commands/files impacted instead of high-level advice.
- When a change spans deployment/runtime behavior, explicitly mention impacted areas in your response (service code, `azure.yaml`, hooks, charts/manifests, and tests).
