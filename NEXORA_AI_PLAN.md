# NEXORA AI — Adaptation Plan

NEXORA AI is the user-facing product created by adapting this existing OpenUltron application. The existing application remains the technical foundation; this project should avoid rebuilding capabilities that already work.

## Leadership

- **NEXUS** is the central AI Director.
- **22 specialist agents** work in seven departments.
- NEXUS receives owner goals, decomposes them into tasks, assigns specialists, coordinates dependencies, reviews results, and reports back.

## Existing capabilities to reuse

- Local and cloud inference engines, including Ollama.
- Existing voice, browser, desktop, and Android functionality.
- Existing frontend and agent management dashboard.
- Existing persistent agent manager, task tracking, and execution lifecycle.
- Existing secure PC/phone pairing where supported.

## Specialist roster

The machine-readable roster is maintained in [configs/nexora/agents.json](configs/nexora/agents.json). It defines 22 specialists across Technology, Design, Marketing, Finance, Content, Support, and Security.

The Compliance & Access Auditor is the proposed fourth Security specialist.

## Operating rules

- Run agents on demand by default; do not require 24/7 execution.
- Use least-privilege access and keep credentials out of prompts, logs, and source files.
- Require owner approval before production merges or deployments, destructive data changes, authentication/security changes, spending/billing changes, or sensitive data exports.
- Agents may prepare changes and tests, but must not bypass owner approval through delegation.
- Use one local model initially with separate role instructions where practical; avoid requiring one model per agent.

## Implementation sequence

1. Inspect the current code and identify supported agent types, templates, and APIs.
2. Apply user-facing NEXORA AI branding while preserving internal package names, imports, paths, and compatibility identifiers.
3. Load or provision the specialist roster through the existing agent manager.
4. Implement NEXUS task routing, coordination, review, and approval gates using existing orchestration primitives.
5. Reuse the Android app and secure PC/phone pairing; extend only where a verified gap exists.
6. Add a restricted UNITARY integration and GitHub workflows.
7. Build, test, and verify the desktop and mobile experiences before calling the adaptation complete.

## Safety boundary

The existing `main` branch is not the working branch. Development is isolated on `nexora-ai/initial-adaptation`. No production deployment or destructive changes are authorized by this plan.
