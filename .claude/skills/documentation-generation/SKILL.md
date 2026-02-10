---
name: Documentation Generation
description: Generate architecture documents, deployment runbooks, SOPs, and knowledge transfer materials
---

# Documentation Generation

## Purpose

Generate structured documentation for cloud solutions including architecture decision records, deployment runbooks, rollback procedures, incident response SOPs, and knowledge transfer documents. All output must comply with `rules/documentation-mandate.md`.

## Document Types

### 1. Architecture Decision Record (ADR)

**Structure** (all 7 sections are mandatory):

```markdown
# ADR-{NNN}: {Title}

## Status
Proposed | Accepted | Deprecated | Superseded

## Context
[Problem or requirement that triggered this decision. Include business constraints and technical constraints.]

## Decision
[What was decided. Specify the cloud platform, services chosen, and configuration approach.]

## Alternatives Considered

### Alternative A: {Name}
- **Pros**: ...
- **Cons**: ...
- **Estimated Monthly Cost**: $X,XXX

### Alternative B: {Name}
- **Pros**: ...
- **Cons**: ...
- **Estimated Monthly Cost**: $X,XXX

## Consequences

### Positive
- ...

### Negative
- ...

## Cost Impact
[Monthly cost delta compared to alternatives. Include a summary table.]
```

### 2. Deployment Runbook

**Structure**:

```markdown
# Deployment Runbook: {Solution Name}

## Pre-requisites

| Tool | Version | Installation |
|---|---|---|
| Terraform | >= 1.5.0 | `brew install terraform` |
| AWS CLI | >= 2.13.0 | `brew install awscli` |

**Required IAM Permissions**: [List specific permissions]
**Environment Variables**: [List with descriptions, no actual secrets]
**Estimated Execution Time**: XX minutes

## Steps

### Step 1: {Action Description}

```bash
{exact CLI command}
```

**Verification**:
```bash
{command to confirm step succeeded}
```
**Expected Output**: {what success looks like}

### Step 2: ...

## Troubleshooting

### Problem 1: {Common failure scenario}
- **Symptom**: ...
- **Cause**: ...
- **Fix**: ...
```

### 3. Rollback Procedure

**Structure**: Identical to Deployment Runbook but with steps executed in reverse order. Each step must undo a specific deployment step.

### 4. Incident Response SOP

**Structure**:

```markdown
# Incident Response SOP: {Scenario}

## Severity Classification

| Severity | Definition | Response Time |
|---|---|---|
| P1 - Critical | Service completely unavailable | 15 minutes |
| P2 - High | Service degraded, impacting users | 1 hour |
| P3 - Medium | Service degraded, limited impact | 4 hours |
| P4 - Low | No user impact | Next business day |

## Response Steps

1. **Detect**: [How the incident is detected - alerts, user reports]
2. **Triage**: [Classify severity using the table above]
3. **Communicate**: [Who to notify and how]
4. **Investigate**: [Diagnostic commands and logs to check]
5. **Mitigate**: [Immediate actions to restore service]
6. **Resolve**: [Root cause fix]
7. **Post-mortem**: [Document timeline, root cause, action items]

## Escalation Contacts

| Role | Contact Method |
|---|---|
| On-call Engineer | [placeholder] |
| Team Lead | [placeholder] |
| Management | [placeholder] |
```

## Example

### Input

```
Generate a deployment runbook for:
- Terraform-based AWS infrastructure
- 1 VPC with 2 private subnets
- 1 RDS PostgreSQL instance
- 1 S3 bucket
- Region: ap-northeast-1
```

### Output (excerpt)

```markdown
# Deployment Runbook: Analytics Platform Infrastructure

## Pre-requisites

| Tool | Version | Installation |
|---|---|---|
| Terraform | >= 1.5.0 | `brew install terraform` |
| AWS CLI | >= 2.13.0 | `brew install awscli` |

**Required IAM Permissions**: `ec2:*`, `rds:*`, `s3:*`, `vpc:*` (scoped to target account)
**Environment Variables**:
- `AWS_PROFILE`: AWS CLI profile name
- `AWS_REGION`: Target region (ap-northeast-1)

**Estimated Execution Time**: 25 minutes

## Steps

### Step 1: Initialize Terraform

```bash
cd environments/prd
terraform init
```

**Verification**:
```bash
terraform providers
```
**Expected Output**: Lists hashicorp/aws provider with pinned version

### Step 2: Review Execution Plan

```bash
terraform plan -out=tfplan
```

**Verification**: Review the plan output. Confirm resource count matches expected: 1 VPC, 2 subnets, 1 RDS instance, 1 S3 bucket.
```

## Quality Checklist

Before delivering any document, verify:

- [ ] All mandatory sections are present
- [ ] Every runbook step has a verification command
- [ ] No placeholder text remains (except escalation contacts which the user must fill)
- [ ] All CLI commands include specific version requirements
- [ ] Document is written in Traditional Chinese with English technical terms
