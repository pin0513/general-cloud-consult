---
name: Cost Control Threshold
description: Cost review gates and budget guardrails for all cloud solutions
---

# Cost Control Threshold

## Applicability

- Applies to: All agents proposing or implementing cloud resources that incur cost

## Rule Content

### Cost Estimation Requirement

1. Every solution proposal must include a monthly cost estimate before implementation begins.
2. Use the platform's native pricing calculator (AWS Pricing Calculator, Azure Pricing Calculator, GCP Pricing Calculator) to generate estimates. Include the calculator URL or export in the deliverable.
3. Break down costs by service, not as a single total. Each line item must show: service name, SKU/tier, quantity, unit price, monthly subtotal.

### Review Thresholds

| Monthly Cost (USD) | Required Action |
|---|---|
| < $500 | Coordinator approval only |
| $500 - $2,000 | Coordinator approval + Cost Optimization Analyst review |
| $2,000 - $10,000 | Coordinator approval + Cost Optimization Analyst review + written justification document |
| > $10,000 | All of the above + user/stakeholder explicit sign-off before implementation |

### Cost Optimization Checks

Before finalizing any solution, verify these optimization opportunities:

1. **Right-sizing**: Confirm compute instances are not over-provisioned. Provide at least 2 alternative instance sizes with cost comparison.
2. **Reserved/Committed use**: For workloads running 24/7, calculate savings from 1-year and 3-year reserved instances or committed use discounts.
3. **Spot/Preemptible**: For fault-tolerant batch workloads, calculate savings from spot (AWS), spot (Azure), or preemptible (GCP) instances.
4. **Storage tiering**: Confirm data is stored in the correct storage class. Move infrequently accessed data to cold/archive tiers.
5. **Idle resource detection**: Flag any resource provisioned but not actively used (unattached disks, idle load balancers, unused elastic IPs).

### Budget Alerts

1. Configure budget alerts at 50%, 80%, and 100% of the approved monthly budget.
2. Use the platform's native budget tool: AWS Budgets, Azure Cost Management, GCP Budget Alerts.
3. Include budget alert configuration in the IaC code.

## Violation Determination

- Solution proposal lacks a cost estimate --> Violation
- Cost estimate shows only a total without per-service breakdown --> Violation
- Solution exceeding $500/month is not reviewed by the Cost Optimization Analyst --> Violation
- Solution exceeding $10,000/month proceeds to implementation without stakeholder sign-off --> Violation
- No budget alert configuration included in the IaC code --> Violation
