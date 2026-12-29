# NEXORA AI integration and approval policy

## GitHub

Use the existing owner-controlled repository and the isolated `nexora-ai/initial-adaptation` branch.

- Start with read access for repository inspection.
- Make changes only on the adaptation branch or a dedicated working branch.
- Prefer pull requests and reviewable commits.
- Do not read, print, copy, or expose repository secrets.
- Do not merge to `main`, publish a release, or deploy without explicit owner approval.
- Never place tokens or passwords in source files, prompts, issues, logs, or commits.

## UNITARY

UNITARY is a separate production application. NEXORA should begin with read-only inspection and test-environment access.

- Do not connect to production Supabase using broad owner credentials.
- Do not modify production users, posts, messages, storage, authentication settings, database schema, Edge Functions, or secrets without explicit approval.
- Prefer a dedicated least-privilege integration identity and test accounts.
- Keep UNITARY's production secrets outside the NEXORA repository and model prompts.
- Require explicit owner approval for production writes, deployments, data exports, and destructive changes.

## NEXUS approval gates

NEXUS may plan, delegate, inspect, draft, and run approved non-destructive tests. It must pause and request owner approval before:

- merging or deploying production code;
- changing authentication, authorization, privacy, or security controls;
- deleting or bulk-changing user data, files, or database records;
- exporting sensitive personal data;
- spending money, enabling paid services, or changing billing;
- granting new agents or integrations broader permissions.

Delegating a task to a specialist does not remove these approval requirements.

## Agent execution

- Run specialist agents on demand by default.
- Use the existing local Ollama model initially; do not require one model per agent.
- Give each agent only the tools needed for its assigned task.
- Keep action logs and report uncertainty or failed tests honestly.
