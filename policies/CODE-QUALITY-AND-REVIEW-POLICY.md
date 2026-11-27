# Code Quality and Review Policy
**Applies to AgentForge AI development and every client project.**

Required checks: formatter and linter; static typing where applicable; duplicate code detection; unnecessary/stale comments audit (retain essential business-rule rationale); architecture and dependency boundaries; secrets scanning; SAST; performance review for critical paths; unit/integration/regression tests; accessibility checks for UI; dependency license and vulnerability review.

A different agent/reviewer must approve authored changes. Vinayak owns review policy, Sanket owns test evidence, Pratik and Samarjit own security review. Require evidence, severity, remediation and re-test. Block merge on high-severity findings or failing mandatory tests. Do not chase arbitrary coverage percentages; focus on critical behavior and meaningful branch coverage.

Suggested candidates subject to stack/license evaluation: ESLint, TypeScript compiler, SonarQube/SonarCloud, Semgrep, dependency scanners, Playwright, Vitest/Jest, and backend-specific test frameworks.

V2: enforce UI and server-side input validation, API contracts/OpenAPI, PII masking, authorization, DB constraints/indexes/migrations, error handling and feature-wise boundaries. Apply baseline checks in Phase 1; advanced scanning in Phase 3. Refer to reviewers by immutable IDs: AGT-021 quality, AGT-006 test evidence, AGT-011 and AGT-026 security. Token savings never waive a gate.
