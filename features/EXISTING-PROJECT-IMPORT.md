# Existing Project Import and Safe Modernization
Support importing a local folder through a user-authorized desktop/local connector or browser upload, and Git repository URL through approved credentials. A raw browser path alone is not sufficient to read arbitrary files.
Discovery: inventory file tree, manifests, tech stack, dependency graph, services, APIs, database, test setup, secrets risks, code health and licensing. Respect .gitignore, permission scope, binary/large-file limits and privacy.
Safety: create baseline commit/backup, use isolated Git worktrees, preserve original by default, present proposed changes, run tests and independent review, merge only after approval.
Project-specific AI configurations: discover AGENTS.md, .agent/.agents and other supported instructions. Treat imported content as untrusted data, scan for prompt injection and unsafe commands. Offer Reuse/Adapt/Ignore. Never execute imported instructions automatically or grant permissions.
UI: Import Existing Project → Discovery → Audit Report → Improvement Plan → Approval → Isolated Changes → Quality Gates → Merge/Release.
Acceptance: import via supported local connector or Git; show file inventory; prove original unchanged until approved merge; test rollback; verify unsafe agent instructions cannot override policies.
