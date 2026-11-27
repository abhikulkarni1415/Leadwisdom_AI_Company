# Developer Guide
Recommended boundaries: apps/web, apps/api, services/orchestrator, services/workspace-runner, packages/agent-registry, packages/provider-adapters, packages/shared-types, infrastructure, docs and tests. Confirm structure during Phase 0.

Core entities: Project, AgentRole, ProviderCredentialReference, Task, Assignment, Workspace, Checkpoint, Review, Approval, AuditEvent, UsageRecord.
Task lifecycle: proposed → approved → queued → running → verifying → review → merged/completed; alternate states paused/failed/cancelled. All transitions logged and idempotent.
API endpoints, schemas and DB migrations must be specified and contract-tested before production.

V2 proposed boundaries: packages/model-router, packages/context-manager, packages/usage-budget; entities ModelCapability, RoutingDecision, ContextManifest, BudgetReservation, PromptVersion and UsageRecord. Keep provider adapters separate from subscription CLI handoffs. Validate contracts and concurrency with tests.
