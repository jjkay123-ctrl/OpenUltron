# NEXORA AI Dashboard Design Specification

Status: PC implementation blueprint. This document describes required screens and behavior; it does not claim that the screens are implemented or operational.

## Product direction

NEXORA AI is a desktop-first, mobile-responsive AI workforce console adapted from OpenUltron. Keep the existing application, routing, component conventions, API contracts, agent manager, authentication and phone-pairing implementation. Reuse existing functionality before adding new services. Preserve internal Ultron package names, identifiers, imports and protocol paths unless a verified technical reason requires a change.

The interface must support both **Dark** and **Light** themes. The default first-run theme is Dark. Provide a visible theme toggle and a persistent user preference using the application's existing settings mechanism. Respect the operating-system preference on first visit when practical. All pages, dialogs, charts, tables, menus, empty states and mobile views must support both themes.

## Global application shell

- Desktop: collapsible left navigation, top bar, central content area and optional right-side details panel.
- Mobile: compact top bar and bottom navigation or a slide-out navigation drawer; never require desktop-width tables.
- Header: NEXORA AI identity, current workspace, global search, notifications, theme toggle, connection indicator and account menu.
- Sidebar sections: Overview; NEXUS; Agents; Departments; Projects & Tasks; Approvals; Integrations; System Health; Activity & Audit; Settings; Phone Access.
- Show the signed-in user's role and permissions. Do not show owner-only controls to other roles.
- Use consistent page titles, breadcrumbs, loading states, empty states, error states and confirmation dialogs.
- Avoid decorative fake metrics. If live data is unavailable, label the value as unavailable or show an honest empty state.

## 1. Owner Overview dashboard

Purpose: one place for the owner to understand and control the whole system.

Widgets:
- System connection and runtime status.
- NEXUS availability and current task.
- Agent totals grouped by idle, running, paused, blocked and failed.
- Tasks grouped by queued, active, awaiting review, completed and failed.
- Approval queue count with direct link.
- Department workload and latest outcomes.
- Local model/provider status and resource summary when the backend exposes reliable data.
- Recent activity and important alerts.

Quick actions:
- Create task.
- Open NEXUS.
- Review approvals.
- Pause/resume permitted agent execution.
- Open system diagnostics.

Owner-only: manage roles, approve protected actions, configure integrations and change global policy. Destructive or security-sensitive actions require a confirmation flow and audit event.

## 2. NEXUS Director workspace

Purpose: monitor the central coordinator's planning and delegation.

Panels:
- Instruction inbox and task composer.
- Plan/decomposition view with task dependencies.
- Assignment map showing which specialist owns each subtask.
- Execution timeline and live status.
- Results awaiting NEXUS review.
- Blocked tasks, failure explanations and retry controls.
- Decision log showing why an agent was selected.

NEXUS must not bypass the approval service. A request for a protected action becomes an approval request and is not executed until the owner approves it. NEXUS cannot approve its own requests.

## 3. Agents directory and agent detail

Directory:
- Exactly 22 specialist entries, grouped by the seven departments in configs/nexora/agents.json.
- Search, department filter, status filter and sort.
- Each card shows name, role, department, status, current task and last activity.
- Clearly distinguish configured agents from provisioned/available runtime agents.

Agent detail:
- Role description and permitted tools.
- Current assignment and task history.
- Output/results and review status.
- Run-on-demand action, pause/resume if supported, and safe cancellation.
- Recent logs and failure details.
- Permission summary. Never expose credentials or secret values.

Do not fabricate live agents from the roster configuration. Until provisioned by the runtime, display a clear "Configured — not provisioned" status.

## 4. Department workspaces

Create seven department pages from the shared department configuration:
- Technology: Software Developer, Backend Engineer, QA Engineer.
- Design: UI/UX Designer, Graphic Designer, Brand Designer.
- Marketing: Marketing Strategist, Social Media Manager, Growth Analyst.
- Finance: Financial Analyst, Budget Controller, Business Analyst.
- Content: Content Writer, Video Producer, Content Editor.
- Support: Customer Support Specialist, Community Manager, Documentation Specialist.
- Security: Security Analyst, Privacy Specialist, Infrastructure Monitor, Compliance & Access Auditor.

Each page includes its mission, member agents, tasks, workload, deliverables, reports and activity. Use one reusable department page template; do not hardcode seven separate dashboard implementations.

## 5. Approvals and governance

Purpose: enforce owner control over high-impact actions.

Approval inbox fields:
- Requesting agent and department.
- Action type and target resource.
- Reason and expected impact.
- Risk level and reversibility.
- Requested time and expiration/status.
- Evidence or proposed diff where applicable.

Protected actions include:
- Production deployments and merges.
- Destructive database, storage, account or file operations.
- Authentication, authorization, security and privacy changes.
- Spending, subscriptions, billing or paid resource changes.
- Sensitive data exports or external sharing.

Actions: inspect details, approve, reject, request changes. Approval must be recorded server-side, tied to the exact proposed action and actor, expire when the proposal changes, and create an immutable audit event. Approval in chat or an agent prompt alone is not sufficient. Agents cannot approve their own requests. No approval means no execution.

## 6. Projects and Tasks

- Project list with owner, status, department, milestones and recent activity.
- Kanban: Backlog, Ready, In Progress, Blocked, Review, Done.
- Task detail: description, assignee, parent/dependencies, due date, status, comments, artifacts and execution history.
- Cross-department project view.
- Filters and search.
- Clearly mark tasks that need human input or approval.
- Use existing task persistence and APIs; do not create a duplicate task database.

## 7. Integrations

Cards for GitHub, UNITARY, Supabase, Ollama/local models, browser tools and phone connectivity/Tailscale where the existing runtime supports them.

Each card shows:
- Connected / disconnected / needs setup / restricted.
- Permission scope and last successful check.
- Safe test-connection action.
- Configuration status without rendering secret values.
- Disconnect/revoke action with confirmation where supported.

Start GitHub with least privilege and read-only access; allow branch/PR workflows only within configured permissions. Never merge to production without owner approval. UNITARY must use dedicated test accounts and a restricted test environment first. Do not alter production data, accounts, storage, schemas, Edge Functions, API keys or secrets without explicit owner approval.

## 8. System Health and Diagnostics

Show only metrics actually provided by the backend:
- Backend/API health.
- Frontend/runtime status.
- Ollama server and selected model status.
- CPU, memory and storage if available.
- Active task/agent execution and error counts.
- Network and paired-phone connection status.
- Recent diagnostic events and logs.

Provide safe diagnostics and copyable error details. Do not expose environment variables, API keys, pairing keys, tokens or private paths unnecessarily.

## 9. Activity and Audit

Chronological event stream with filters for actor, department, task, integration, event type and time range. Distinguish ordinary activity from security events and owner approvals. Audit records should include actor, action, target, outcome, timestamp and approval reference when relevant. Do not allow agents to edit or delete audit records.

## 10. Settings

- Appearance: Dark, Light, System.
- Profile and session settings using existing auth.
- Agent execution defaults: on-demand by default.
- Notification preferences.
- Permission and approval policy visibility.
- Model/provider configuration status (secret values masked).
- Data and diagnostics controls.
- About/version information.

Do not add new sign-in providers or change authentication behavior as part of dashboard styling.

## 11. Phone Access

Mobile-optimized owner view for sending NEXUS instructions, viewing task progress, reviewing approvals, reading reports and checking PC connectivity. Reuse the existing phone pairing and Tailscale security model. Do not expose the desktop API publicly or invent a new pairing mechanism. PC must be powered on, online and running for PC-local tools/models.

## Theme system

Use semantic design tokens rather than hardcoded colors in components.

Dark theme:
- Page background: deep cosmic charcoal/plum.
- Surfaces: layered dark violet/neutral panels.
- Text: high-contrast off-white with muted secondary text.
- Accent: restrained violet/lavender; reserve status colors for meaning.
- Borders: subtle neutral-violet.

Light theme:
- Page background: soft neutral white.
- Surfaces: white and pale neutral panels.
- Text: dark charcoal with readable secondary text.
- Accent: accessible deep violet.
- Borders: subtle cool gray.

Both themes:
- Keep semantic status colors consistent and pair color with text/icon.
- Meet WCAG AA contrast for normal text and interactive controls.
- Provide visible keyboard focus, accessible labels and reduced-motion support.
- Charts, code/log panels, tooltips, dropdowns and dialogs must use theme tokens.
- Avoid flashing during theme initialization; apply saved/system preference before rendering when existing architecture permits.

## Shared component inventory

Build/reuse shared components before page-specific layouts:
- AppShell, Sidebar, MobileNavigation, TopBar.
- ThemeProvider/ThemeToggle using existing frontend conventions.
- PageHeader, Breadcrumbs, StatusBadge, MetricCard.
- AgentCard, AgentTable, DepartmentCard.
- TaskBoard, TaskCard, TaskDetailPanel.
- ApprovalCard, ApprovalDetail, ConfirmationDialog.
- IntegrationCard, ConnectionStatus.
- ActivityTimeline, AuditTable.
- EmptyState, LoadingState, ErrorState, PermissionGate.
- ResponsiveDataTable and FilterBar.

Prefer existing component libraries and styles in the repository. Do not introduce a new UI framework without a clear need.

## Suggested routes (adapt to the existing router)

- /dashboard
- /nexus
- /agents
- /agents/:agentId
- /departments/:departmentId
- /projects
- /projects/:projectId
- /tasks/:taskId
- /approvals
- /integrations
- /system
- /activity
- /settings
- /phone

Do not break existing routes or API paths. Map these concepts onto the current router after inspecting it.

## PC implementation sequence

1. Inspect current frontend router, layout, theme/styling approach, component library, auth/role model and backend API contracts.
2. Record existing components and APIs to reuse; do not duplicate agent/task management.
3. Implement semantic Dark/Light/System theme support and responsive application shell.
4. Implement Owner Overview with real backend data and honest unavailable states.
5. Implement Agents directory/detail and reusable Department workspace using the roster config.
6. Implement NEXUS planning/monitoring view using actual orchestration/task APIs.
7. Implement Projects/Tasks using existing persistence.
8. Implement server-enforced Approvals and audit trail before enabling protected actions.
9. Implement Integrations, System Health, Activity and Phone Access using supported APIs.
10. Add responsive, accessibility, theme, permission and workflow tests.
11. Run frontend build and Python/backend tests; fix failures.
12. Verify locally on desktop and mobile-sized viewport. Do not deploy or merge to main without explicit owner approval.

## Acceptance criteria

- Every listed dashboard has a route, navigation entry, responsive layout, loading/empty/error states and permission checks.
- Dark and Light themes work consistently on every route and persist across reloads; System preference is optional but recommended.
- All 22 specialists and seven departments are generated from the canonical roster config, not duplicated hardcoded arrays.
- Configured-but-not-provisioned agents are not shown as running.
- Dashboard metrics are sourced from real APIs or explicitly marked unavailable.
- Protected actions are blocked server-side until an authorized owner approval is recorded.
- Agent execution defaults to on-demand.
- Secrets and tokens never appear in dashboard output or logs.
- Existing desktop, Android, browser, voice, local AI and phone-pairing functionality remains intact.
- No production deployment, merge or UNITARY production mutation occurs without explicit owner approval.
