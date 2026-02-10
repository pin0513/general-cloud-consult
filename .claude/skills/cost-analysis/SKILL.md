---
name: Cost Analysis
description: Calculate cloud infrastructure costs and generate optimization recommendations with savings estimates
---

# Cost Analysis

## Purpose

Calculate the total cost of a proposed or existing cloud architecture, identify optimization opportunities, and produce a structured cost report with actionable savings recommendations.

## Input Requirements

You must receive at least one of the following:

1. **Architecture proposal**: List of cloud resources with specifications (instance types, storage sizes, data transfer estimates)
2. **Existing infrastructure**: Cloud resource inventory (from IaC code, cloud console export, or manual list)
3. **Cost anomaly**: A specific cost spike or budget overrun to investigate

## Analysis Process

### Step 1: Resource Inventory

List every billable resource with these columns:

| Service | SKU/Tier | Quantity | Region | Usage (hours/month or GB/month) |
|---|---|---|---|---|

### Step 2: Unit Price Lookup

For each resource, look up the current on-demand price from the official pricing page. Include the pricing URL.

### Step 3: Monthly Cost Calculation

Calculate: `Quantity x Unit Price x Usage = Monthly Cost`

### Step 4: Optimization Analysis

For each resource, evaluate:

1. **Right-sizing**: Is the instance over-provisioned? Recommend a smaller SKU if CPU/memory utilization is expected below 40%.
2. **Reserved pricing**: Calculate 1-year and 3-year reserved/committed savings for 24/7 workloads.
3. **Spot/Preemptible**: Calculate savings for fault-tolerant workloads.
4. **Storage tiering**: Recommend cold/archive storage for data accessed less than once per month.
5. **Idle resources**: Flag resources with zero or near-zero utilization.

### Step 5: Report Generation

Produce the final report in this format.

## Output Format

```markdown
# Cost Analysis Report

## Summary

| Metric | Value |
|---|---|
| Total Monthly Cost (On-Demand) | $X,XXX |
| Total Annual Cost (On-Demand) | $XX,XXX |
| Optimized Monthly Cost | $X,XXX |
| Potential Monthly Savings | $XXX (XX%) |

## Detailed Breakdown

| # | Service | SKU | Qty | Region | Monthly Cost | Notes |
|---|---|---|---|---|---|---|
| 1 | EC2 | m5.xlarge | 3 | us-east-1 | $XXX | 24/7 workload |
| 2 | RDS | db.r5.large | 1 | us-east-1 | $XXX | Multi-AZ |
| ... | ... | ... | ... | ... | ... | ... |
| **Total** | | | | | **$X,XXX** | |

## Optimization Recommendations

### 1. [Recommendation Title]
- **Current**: [Current configuration and cost]
- **Recommended**: [Proposed configuration and cost]
- **Monthly Savings**: $XXX (XX%)
- **Risk Level**: Low / Medium / High
- **Implementation Effort**: [Estimated time]

## Cost Threshold Review

- [ ] Under $500/month: Coordinator approval only
- [ ] $500-$2,000/month: Cost Optimization Analyst reviewed
- [ ] $2,000-$10,000/month: Written justification attached
- [ ] Over $10,000/month: Stakeholder sign-off required
```

## Example

### Input

```
Platform: AWS
Resources:
- 3x EC2 m5.xlarge (24/7, us-east-1)
- 1x RDS db.r5.large PostgreSQL Multi-AZ (us-east-1)
- 1x S3 bucket (500 GB, standard tier, 10,000 GET/month)
- 1x ALB (100 GB data processed/month)
```

### Output (excerpt)

```markdown
## Summary

| Metric | Value |
|---|---|
| Total Monthly Cost (On-Demand) | $1,247 |
| Total Annual Cost (On-Demand) | $14,964 |
| Optimized Monthly Cost | $842 |
| Potential Monthly Savings | $405 (32.5%) |

## Optimization Recommendations

### 1. Convert EC2 to 1-Year Reserved Instances
- **Current**: 3x m5.xlarge on-demand = $561/month
- **Recommended**: 3x m5.xlarge 1-year RI (All Upfront) = $354/month
- **Monthly Savings**: $207 (36.9%)
- **Risk Level**: Low
- **Implementation Effort**: 15 minutes via AWS Console or CLI
```

## Applicable Rules

- Follow `rules/cost-control-threshold.md` for review gates
- Include pricing calculator URLs as sources
