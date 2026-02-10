---
name: IaC Template Generation
description: Generate production-ready Infrastructure as Code templates for Terraform, CloudFormation, and Bicep
---

# IaC Template Generation

## Purpose

Generate production-ready IaC templates that comply with the team's security baseline, multi-cloud consistency rules, and cost control thresholds. Templates must be immediately deployable without manual modification.

## Supported Platforms and Tools

| Cloud Platform | IaC Tool | File Extension |
|---|---|---|
| Multi-cloud or default | Terraform (HCL) | `.tf` |
| AWS-only projects | CloudFormation (YAML) | `.yaml` |
| Azure-only projects | Bicep | `.bicep` |

## Input Requirements

You must collect all of the following before generating a template:

1. **Target platform**: AWS, Azure, GCP, or multi-cloud
2. **Resource list**: Specific services to provision (e.g., "3 EC2 instances, 1 RDS PostgreSQL, 1 S3 bucket")
3. **Environment**: `dev`, `stg`, or `prd`
4. **Region**: Target deployment region
5. **Project name**: For naming convention compliance
6. **Special requirements**: HA, DR, specific compliance frameworks

## Output Structure

### Terraform Output

```
modules/
  {service}/
    main.tf
    variables.tf
    outputs.tf
environments/
  {env}/
    main.tf          # Module calls
    variables.tf     # Environment-specific values
    terraform.tfvars # Variable values
    backend.tf       # Remote state configuration
```

### Template Requirements

1. **Provider versioning**: Pin the provider version using `required_providers` with `~>` constraint.
2. **Variable validation**: Every variable must have a `description`, a `type`, and a `validation` block where applicable.
3. **Naming**: All resource names must follow the pattern in `rules/multi-cloud-consistency.md`.
4. **Tags**: All resources must include the 6 mandatory tags defined in `rules/multi-cloud-consistency.md`.
5. **Security**: All resources must comply with `rules/security-baseline.md` (encryption, private endpoints, no public IPs on compute).
6. **State locking**: Backend configuration must include state locking (DynamoDB for AWS, blob lease for Azure, GCS for GCP).

## Example

### Input

```
Platform: AWS
Resources: 1 VPC, 2 private subnets, 1 RDS PostgreSQL (db.t3.medium), 1 S3 bucket
Environment: prd
Region: ap-northeast-1
Project: analytics
```

### Output (Terraform excerpt)

```hcl
terraform {
  required_version = ">= 1.5.0"

  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.30"
    }
  }

  backend "s3" {
    bucket         = "analytics-prd-tfstate-apne1-01"
    key            = "infrastructure/terraform.tfstate"
    region         = "ap-northeast-1"
    dynamodb_table = "analytics-prd-tflock-apne1-01"
    encrypt        = true
  }
}

resource "aws_db_instance" "main" {
  identifier     = "analytics-prd-db-apne1-01"
  engine         = "postgres"
  engine_version = "15.4"
  instance_class = "db.t3.medium"

  storage_encrypted   = true
  publicly_accessible = false
  multi_az            = true

  backup_retention_period = 30

  tags = {
    Environment = "prd"
    Project     = "analytics"
    Owner       = "cloud-team"
    CostCenter  = "CC-1234"
    ManagedBy   = "terraform"
    CreatedDate = "2026-02-09"
  }
}
```

## Validation Checklist

Before delivering any template, verify:

- [ ] Provider version is pinned
- [ ] All variables have description and type
- [ ] All resources follow naming convention
- [ ] All resources have 6 mandatory tags
- [ ] Encryption at rest is enabled on all storage/database resources
- [ ] No public IPs on compute resources (unless load balancer)
- [ ] Remote state backend is configured with locking
- [ ] `terraform validate` passes without errors
