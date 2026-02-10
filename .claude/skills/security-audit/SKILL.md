---
name: Security Audit
description: Audit cloud infrastructure configurations against security baselines and generate remediation reports
---

# Security Audit

## Purpose

Audit cloud infrastructure configurations (IaC code, architecture designs, or resource descriptions) against the team's security baseline. Identify vulnerabilities, non-compliance issues, and produce a structured remediation report.

## Input Requirements

Accept any of the following as audit input:

1. **IaC code**: Terraform, CloudFormation, or Bicep files
2. **Architecture document**: Diagram or description of cloud resources and their configurations
3. **Resource inventory**: List of deployed resources with their current settings
4. **Specific concern**: A targeted security question about a particular configuration

## Audit Checklist

Evaluate every item against `rules/security-baseline.md`. Mark each as PASS, FAIL, or N/A.

### Identity and Access Management

| # | Check | Severity |
|---|---|---|
| IAM-01 | MFA enabled for all human user accounts | CRITICAL |
| IAM-02 | No wildcard (*) actions in IAM policies | CRITICAL |
| IAM-03 | No wildcard (*) resources in IAM policies | CRITICAL |
| IAM-04 | Permissions assigned to roles, not individual users | HIGH |
| IAM-05 | Service account credentials have max 1-hour lifetime | HIGH |
| IAM-06 | Access key rotation configured (90-day max) | MEDIUM |

### Network Security

| # | Check | Severity |
|---|---|---|
| NET-01 | All compute inside VPC/VNet | CRITICAL |
| NET-02 | No public IPs on non-LB/bastion instances | CRITICAL |
| NET-03 | No 0.0.0.0/0 inbound except port 443 on LB | CRITICAL |
| NET-04 | VPC Flow Logs / NSG Flow Logs enabled | HIGH |
| NET-05 | Private endpoints used for managed services | HIGH |

### Data Protection

| # | Check | Severity |
|---|---|---|
| DAT-01 | Encryption at rest on all storage services | CRITICAL |
| DAT-02 | TLS 1.2+ for all data in transit | CRITICAL |
| DAT-03 | Object storage versioning enabled | HIGH |
| DAT-04 | Database backup retention >= 30 days | HIGH |

### Logging and Monitoring

| # | Check | Severity |
|---|---|---|
| LOG-01 | Cloud audit logging enabled (CloudTrail/Activity Log/Audit Logs) | CRITICAL |
| LOG-02 | Centralized log storage with 90-day retention | HIGH |
| LOG-03 | Alerts configured for unauthorized API calls | HIGH |
| LOG-04 | Alerts configured for root/owner account usage | HIGH |

## Output Format

```markdown
# Security Audit Report

## Audit Metadata

| Field | Value |
|---|---|
| Audit Date | YYYY-MM-DD |
| Auditor | Security & Compliance Auditor |
| Scope | [Description of audited resources] |
| Input Type | IaC Code / Architecture Document / Resource Inventory |

## Summary

| Severity | Pass | Fail | N/A |
|---|---|---|---|
| CRITICAL | X | X | X |
| HIGH | X | X | X |
| MEDIUM | X | X | X |
| **Total** | **X** | **X** | **X** |

## Findings

### [FAIL] IAM-02: Wildcard Actions in IAM Policy (CRITICAL)

**Location**: `modules/iam/main.tf`, line 42
**Current Configuration**:
```hcl
statement {
  actions   = ["s3:*"]
  resources = ["*"]
}
```
**Risk**: Grants unrestricted S3 access, violating least-privilege principle
**Remediation**:
```hcl
statement {
  actions   = ["s3:GetObject", "s3:PutObject"]
  resources = ["arn:aws:s3:::my-bucket/*"]
}
```
**Effort**: 30 minutes
**Reference**: https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html

## Remediation Priority

1. Fix all CRITICAL findings before deployment
2. Fix all HIGH findings within 7 days of deployment
3. Fix all MEDIUM findings within 30 days of deployment
```

## Example

### Input

```hcl
resource "aws_security_group" "web" {
  ingress {
    from_port   = 0
    to_port     = 65535
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }
}
```

### Output (excerpt)

```markdown
### [FAIL] NET-03: Unrestricted Inbound Access (CRITICAL)

**Location**: `main.tf`, security group "web"
**Current Configuration**: Allows all TCP ports (0-65535) from 0.0.0.0/0
**Risk**: Exposes all ports to the entire internet. Attackers can reach any service running on the instance.
**Remediation**: Restrict to port 443 only for HTTPS traffic, or limit source CIDR to known IP ranges.
```

## Applicable Rules

- All checks are derived from `rules/security-baseline.md`
- Report format must comply with `rules/documentation-mandate.md`
