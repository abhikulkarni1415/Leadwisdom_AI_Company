# Self-build execution contract
Applies to Claude Code, Codex and any approved coding tool building AgentForge itself, before Phase 1 as well as during later phases.
1. Read START-HERE and the master prompt once; use the requirement index and relevant files thereafter.
2. For each task record requirement IDs, risk, recommended model/effort, minimum context, budget estimate or unknown, and acceptance tests.
3. Use local search, compiler, linter, tests and Git before additional AI calls. Do not delegate trivial deterministic work to an agent.
4. Implement the entire approved task, run checks, obtain independent review, and record actual usage if available. Do not claim unavailable CLI subscription telemetry.
5. Checkpoint with commit/ref, changed files, completed and pending steps, test evidence and next action. Resume from that checkpoint, not from the full conversation.
6. At each phase gate report measured/estimated/unknown usage, total retries, routing decisions, requirements and test evidence. Stop for owner approval if mandatory checks fail or budget is exhausted.
Use a compact AGENTS.md as canonical shared coding guidance; CLAUDE.md points to it. Do not duplicate the full specification in every session. If tool switching is unavailable, give the owner the recommended model/effort and a short handoff.
