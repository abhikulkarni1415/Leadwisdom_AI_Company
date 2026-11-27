# Project Estimation, Pricing and Quotation Engine
Inputs: requirements, work breakdown structure, complexity, target platforms, integrations, security/compliance, QA, deployment, maintenance, staffing assumptions, currency, taxes and payment milestones.
Calculate estimated effort range (optimistic/base/pessimistic), delivery schedule with dependencies and capacity, direct labor cost, model/API token costs, cloud/storage/network costs, third-party subscriptions, test and maintenance costs, contingency, markup or margin, taxes and final client quote. Clearly separate markup from profit margin.
Formula: estimated cost = effort hours × hourly cost + estimated model/API + cloud + integration + QA/security + contingency; quoted price = estimated cost × (1 + markup rate) + applicable taxes. If margin target is used, quoted price before tax = cost/(1-margin).
Maintain assumptions, confidence ranges, exclusions, quote version, client approval, change orders and actual-versus-estimate variance. Do not present hypothetical costs as market-verified quotes.
UI: Requirements → Scope/WBS → Cost Breakdown → Scenarios → Quotation PDF/Export (once implemented) → Actuals Tracking.
Acceptance: deterministic calculations with tests, rounding/currency/tax rules, margin-vs-markup validation, versioned quotes, editable assumptions and change impact tracking.

V2: include all retries, reviews and background overhead where attributable. Distinguish subscription allocation assumptions from metered API charges; unknown usage is not zero.
