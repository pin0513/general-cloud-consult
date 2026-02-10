---
name: Documentation Mandate
description: Every solution must include complete documentation and operational runbooks before delivery
---

# Documentation Mandate

## Applicability

- Applies to: All agents producing deliverables of any kind

## Rule Content

### Required Documents Per Solution

Every completed solution must deliver these documents:

| Document | Owner | Format |
|---|---|---|
| Architecture Decision Record (ADR) | Multi-Cloud Architect or platform specialist | Markdown with Mermaid/ASCII diagrams |
| Deployment Runbook | Implementing agent (platform specialist or DevOps expert) | Step-by-step Markdown with exact CLI commands |
| Rollback Procedure | Implementing agent | Step-by-step Markdown with verification commands |
| Incident Response SOP | Security & Compliance Auditor | Numbered procedure with escalation contacts |
| Cost Summary | Cost Optimization Analyst | Markdown table with per-service breakdown |
| Change Log | Coordinator | Markdown table with date, author, description |

### Architecture Decision Record (ADR) Structure

Every ADR must contain these sections in order:

1. **Title**: One-line description of the decision
2. **Status**: Proposed / Accepted / Deprecated / Superseded
3. **Context**: The problem or requirement that triggered this decision
4. **Decision**: What was decided and on which platform
5. **Alternatives Considered**: At least 2 alternatives with pros/cons comparison
6. **Consequences**: Positive and negative outcomes of the decision
7. **Cost Impact**: Monthly cost delta compared to alternatives

### Runbook Quality Standards

1. Every step must be a single executable action (one CLI command or one console action).
2. Every step must include a verification command that confirms the step succeeded.
3. Include pre-requisites at the top: required CLI tools (with versions), IAM permissions, and environment variables.
4. Include estimated execution time for the entire runbook.
5. Include a "Troubleshooting" section at the end covering the 3 most common failure scenarios.

### Documentation Review Gate

No solution is considered complete until the Documentation Specialist has reviewed and approved all documents. The Coordinator must verify this approval before closing the task.

## Violation Determination

- Solution is delivered without any of the 6 required documents --> Violation
- ADR is missing any of the 7 required sections --> Violation
- Runbook step does not include a verification command --> Violation
- Solution is marked complete without Documentation Specialist review --> Violation
