---
name: Security Baseline
description: Minimum security standards that all cloud solutions must satisfy before delivery
---

# Security Baseline

## Applicability

- Applies to: All agents producing architecture designs, IaC code, or deployment configurations

## Rule Content

### Identity and Access Management

1. Enable MFA for all human user accounts. Service accounts are exempt from MFA but must use short-lived credentials (maximum 1 hour token lifetime).
2. Apply the principle of least privilege to every IAM policy. No wildcard (`*`) actions or resources in production environments.
3. Use role-based access control (RBAC). Assign permissions to roles, not directly to individual users.
4. Rotate all access keys and secrets every 90 days. Automate rotation using the platform's native secret manager (AWS Secrets Manager, Azure Key Vault, GCP Secret Manager).

### Network Security

1. Place all workloads inside a VPC/VNet. No compute instance may have a public IP unless it serves as a load balancer or bastion host.
2. Restrict Security Group / NSG inbound rules to specific IP ranges and ports. Port 0.0.0.0/0 is prohibited except for port 443 on public-facing load balancers.
3. Enable VPC Flow Logs (AWS), NSG Flow Logs (Azure), or VPC Flow Logs (GCP) on all production networks.
4. Use private endpoints for all managed services (databases, storage, queues) that support them.

### Data Protection

1. Enable encryption at rest for all storage services (S3, Blob Storage, Cloud Storage, RDS, Cosmos DB, Cloud SQL).
2. Enforce TLS 1.2 or higher for all data in transit.
3. Enable versioning on all object storage buckets used for production data.
4. Configure automated backups with a minimum retention period of 30 days for databases.

### Logging and Monitoring

1. Enable cloud-native audit logging: AWS CloudTrail, Azure Activity Log, GCP Cloud Audit Logs.
2. Centralize all logs into a single log analytics workspace or bucket with a minimum retention of 90 days.
3. Configure alerts for: unauthorized API calls, root/owner account usage, security group changes, IAM policy changes.

### Compliance Checks

1. Run the platform's native security assessment before delivery: AWS Security Hub, Azure Defender for Cloud, GCP Security Command Center.
2. Document all findings with severity HIGH or CRITICAL and provide remediation steps.

## Violation Determination

- Solution deploys a compute instance with a public IP that is not a load balancer or bastion host --> Violation
- IAM policy contains `Action: "*"` or `Resource: "*"` in a production environment --> Violation
- Storage service does not have encryption at rest enabled --> Violation
- No audit logging configuration included in the IaC code --> Violation
- MFA is not enforced for human user accounts --> Violation
