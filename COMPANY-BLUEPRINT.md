# Company Blueprint
## Product
AgentForge AI is a human-supervised, multi-agent software development platform, used both to build itself and later to build client software.

## MVP
Project creation, agent registry and editable names, tasks, cost-aware model routing, checkpoints, approvals, Git integration, Code Quality Center, provider configuration, audit logs, bilingual dashboard, guided onboarding, user/developer help.

## Future capabilities
3D interactive web experiences; media-generation applications using licensed provider APIs; complex calculation engines with reference-data validation; Graphify architecture visualization subject to evaluation; optional additional integrations.

## Architecture boundaries
UI / API gateway / identity & RBAC / project service / task orchestrator / provider adapters / agent registry / workspace runner / Git service / quality gates / checkpoint store / audit & observability / docs.
Use least privilege, encrypted secrets, immutable agent IDs, idempotent tasks, explicit state transitions and provider-specific terms compliance.
Concurrency: isolated Git worktrees, controlled merges, no simultaneous writes to shared mutable workspaces.

## Delivery phases
0 Audit and requirements confirmation.
1 Working vertical slice and bilingual dashboard.
2 Checkpoints, recovery, routing, permissions, audit.
3 Quality gates, security and CI.
4 Advanced domain and media/3D capabilities after validated demand.

## V2 phase amendments
Phase 1 includes basic task-risk routing, context minimization, usage telemetry, budget caps, token dashboard and independent review/security baseline. Phase 2 expands recovery, provider failover, caching and optimization. Phase 3 adds advanced quality/CI; Phase 3b adds import and quotation; Phase 3c adds portfolios, scheduled improvement and hiring proposals. Phase 4 remains advanced domain/media after validated demand. See policies/TOKEN-EFFICIENCY.md. The 28 initial roles are expandable with owner approval.
