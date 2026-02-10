---
name: Multi Cloud Consistency
description: Cross-platform naming, tagging, and architecture standards for multi-cloud environments
---

# Multi Cloud Consistency

## Applicability

- Applies to: All agents producing architecture designs, IaC code, or documentation across AWS, Azure, and GCP

## Rule Content

### Resource Naming Convention

Use this pattern for all cloud resources: `{project}-{environment}-{service}-{region-short}-{sequence}`

| Component | Format | Examples |
|---|---|---|
| project | lowercase, max 10 chars | `myapp`, `crm`, `analytics` |
| environment | `dev`, `stg`, `prd` | Fixed values only |
| service | lowercase abbreviation | `vm`, `db`, `lb`, `vnet`, `gke` |
| region-short | platform-specific short code | `use1` (us-east-1), `ase` (australiasoutheast), `asen1` (asia-northeast1) |
| sequence | 2-digit number | `01`, `02` |

Example: `myapp-prd-db-use1-01`

### Mandatory Tags / Labels

Every cloud resource must have these tags (AWS/Azure) or labels (GCP):

| Tag Key | Description | Example Value |
|---|---|---|
| `Environment` | Deployment environment | `dev`, `stg`, `prd` |
| `Project` | Project or product name | `myapp` |
| `Owner` | Responsible team or person | `cloud-team` |
| `CostCenter` | Budget allocation code | `CC-1234` |
| `ManagedBy` | Tool that manages the resource | `terraform`, `cloudformation` |
| `CreatedDate` | Resource creation date | `2026-02-09` |

### Architecture Consistency

1. Use equivalent services across platforms. Document the mapping explicitly:
   - Compute: EC2 / Azure VM / Compute Engine
   - Managed Kubernetes: EKS / AKS / GKE
   - Object Storage: S3 / Blob Storage / Cloud Storage
   - Relational DB: RDS / Azure SQL / Cloud SQL
   - DNS: Route 53 / Azure DNS / Cloud DNS
   - CDN: CloudFront / Azure Front Door / Cloud CDN

2. Use the same network CIDR planning across clouds. Reserve non-overlapping ranges per cloud to enable future cross-cloud connectivity.

3. Maintain identical environment tiers (dev/stg/prd) across all platforms. Do not create environments that exist on one cloud but not another unless explicitly justified in documentation.

### IaC Consistency

1. Use Terraform as the default IaC tool for multi-cloud deployments. Use CloudFormation only for AWS-only projects and Bicep only for Azure-only projects.
2. Organize Terraform code with the same module structure regardless of target platform.
3. Store all IaC state files in the platform's native remote backend (S3 + DynamoDB, Azure Storage, GCS).

## Violation Determination

- Resource name does not follow the naming convention pattern --> Violation
- Resource is missing any of the 6 mandatory tags/labels --> Violation
- Multi-cloud architecture uses different CIDR ranges that overlap --> Violation
- Terraform module structure differs between cloud platforms without documented justification --> Violation
