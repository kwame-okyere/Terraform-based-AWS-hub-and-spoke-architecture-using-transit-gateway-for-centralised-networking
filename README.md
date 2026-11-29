# AWS Hub-and-Spoke Network with Terraform

A Terraform project that defines an AWS hub-and-spoke network using an AWS Transit Gateway. The configuration creates production, development, and shared-services VPCs, one subnet in each VPC, a Transit Gateway, VPC attachments, and separate Transit Gateway route tables for segmentation.

> This repository contains infrastructure definitions only. It has not been deployed, and end-to-end connectivity or isolation has not been verified.

## Project Overview

The objectives of this project are to:

- Provision multiple isolated AWS VPC networks with Terraform.
- Use AWS Transit Gateway as the central routing hub.
- Separate shared-services traffic from spoke VPC traffic using Transit Gateway route tables.
- Demonstrate repeatable infrastructure implementation with `for_each`, local values, variables, and provider dependency locking.

## Architecture

```mermaid
flowchart TB
    TGW["AWS Transit Gateway<br/>TGW: tgw"]

    PROD_RT["TGW Route Table<br/>spokes-rtb"]
    SHARED_RT["TGW Route Table<br/>shared-rtb"]

    PROD["Production VPC<br/>10.0.0.0/16<br/>Subnet: 10.0.1.0/24"]
    DEV["Development VPC<br/>10.1.0.0/16<br/>Subnet: 10.1.1.0/24"]
    SHARED["Shared Services VPC<br/>10.2.0.0/16<br/>Subnet: 10.2.1.0/24"]

    PROD ---|VPC attachment| TGW
    DEV ---|VPC attachment| TGW
    SHARED ---|VPC attachment| TGW

    PROD_RT -. "associated with prod and dev" .- PROD
    SHARED_RT -. "associated with shared" .- SHARED

    PROD_RT -. "propagates shared routes" .- SHARED_RT
    SHARED_RT -. "propagates prod/dev routes" .- PROD_RT
```

The repository creates three VPCs with one `/24` subnet apiece in availability zone `<region>a`.

## Why Transit Gateway Instead of VPC Peering

AWS Transit Gateway is used instead of direct VPC peering to provide a central, scalable attachment point:

- A Transit Gateway supports many VPC attachments through a hub-and-spoke topology without maintaining a separate peering connection for every VPC pair.
- Transit Gateway route tables provide transitive routing policies and separate route domains.
- VPC peering requires a nontransitive mesh: a spoke cannot route through another peered VPC to reach a third VPC without additional peering connections.
- Transit Gateway route-table separation can reduce the scope of route propagation without changing VPC CIDRs.

Cost and latency trade-offs should be considered:

- Transit Gateway attachments and inter-AZ data processing incur AWS charges. Deployment may create billable resources.
- A Transit Gateway can introduce a routing hop and associated data-processing latency compared with direct VPC peering.
- Peering may have lower operational complexity and cost for a small, fixed set of VPCs that require full-mesh connectivity.
- A Transit Gateway is generally more suitable as the topology grows or when centralized routing and route-table segmentation are required.

## Transit Gateway Routing

Default Transit Gateway route-table association and propagation are disabled.

| Attachment | Associated route table | Propagated routes |
| --- | --- | --- |
| Production | `spokes-rtb` | Routes from shared VPC propagate here; production routes propagate to `shared-rtb` |
| Development | `spokes-rtb` | Routes from shared VPC propagate here; development routes propagate to `shared-rtb` |
| Shared | `shared-rtb` | Production and development routes propagate here; shared routes propagate to `spokes-rtb` |

The current configuration assumes the following intended segmentation:

| Source | Production | Development | Shared services |
| --- | --- | --- | --- |
| Production | — | Not intended directly | Intended |
| Development | Not intended directly | — | Intended |
| Shared services | Intended | Intended | — |

This matrix describes the intended routing policy. It is not evidence that the policy is reachable or effective. The VPC route tables do not currently contain routes to the Transit Gateway, and no workloads or validation resources are included.

## Terraform Implementation

### Resources

`main.tf` uses:

- `for_each = var.spokes` to create the production, development, and shared VPCs.
- `cidrsubnet()` to derive each VPC subnet CIDR from its parent CIDR.
- `local.subnets` to map subnet names to VPC, Availability Zone, and subnet index.
- `for_each = aws_ec2_transit_gateway_vpc_attachment.this` to associate or propagate each attachment to a route table.
- Conditional expressions to assign production and development attachments to the spokes route domain and the shared attachment to the shared route domain.

Terraform resource identity is stable because names are derived from map keys:

- VPCs: `aws_vpc.this["prod"]`, `aws_vpc.this["dev"]`, `aws_vpc.this["shared"]`
- Subnets: `aws_subnet.this["prod_sub"]`, `aws_subnet.this["dev_sub"]`, `aws_subnet.this["shared_sub"]`
- Attachments: `aws_ec2_transit_gateway_vpc_attachment.this["prod"]`, and corresponding keys for `dev` and `shared`
- Transit Gateway route tables: `aws_ec2_transit_gateway_route_table.this["spokes"]` and `aws_ec2_transit_gateway_route_table.this["shared"]`

### Variables

`variables.tf` defines:

| Variable | Type | Default | Purpose |
| --- | --- | --- | --- |
| `region` | `string` | `eu-north-1` | AWS region and subnet Availability Zone prefix |
| `spokes` | `map(string)` | Production `10.0.0.0/16`, development `10.1.0.0/16`, shared `10.2.0.0/16` | VPC names and CIDR blocks |

All subnets use availability zone `<region>a`. If the selected region has no zone ending in `a`, deployment may fail.

### Provider

`providers.tf` requires the HashiCorp AWS provider with the constraint `~> 5.0` and configures it using `var.region`.

`.terraform.lock.hcl` locks provider package version `5.100.0`, including its package hashes. The lock file makes provider selection more reproducible across Terraform runs and should be committed for shared infrastructure repositories.

## Repository Structure

```text
.
├── .gitignore
├── .terraform.lock.hcl
├── README.md
├── main.tf
├── providers.tf
└── variables.tf
```

## Prerequisites

- Terraform 1.0 or later
- AWS CLI, or an IAM role and environment recognized by the AWS provider
- AWS credentials with permission to create VPC, subnet, and Transit Gateway resources
- Non-overlapping CIDR values for all VPCs
- Sufficient service quotas for the target region

No remote state backend is configured. The repository is suitable for local planning and learning, but a team or production workflow should add a state backend with locking and encryption.

## Plan-Only Usage

Initialize providers and modules:

```bash
terraform init
```

Check formatting:

```bash
terraform fmt -check
```

Validate configuration syntax and provider-level consistency:

```bash
terraform validate
```

Render the execution plan without applying it:

```bash
terraform plan
```

To calculate a plan for custom values:

```bash
terraform plan -var='region=eu-west-1' \
  -var='spokes={prod="10.10.0.0/16",dev="10.11.0.0/16",shared="10.12.0.0/16"}'
```

## Verified Validation Evidence

The repository configuration was evaluated with:

- `terraform fmt -check` — passed
- `terraform validate` — passed
- `terraform plan` — reported **18 resources to add, 0 to change, and 0 to destroy**

These checks validate formatting, configuration, and the proposed Terraform plan. They do not confirm successful deployment or network behavior.

## Repository Security and `.gitignore`

The repository should not contain AWS access keys, secret keys, session tokens, or unencrypted state containing sensitive values.

Terraform-generated local state and dependency directories should remain excluded with entries such as:

```gitignore
.terraform/
*.tfstate
*.tfstate.backup
*.tfvars
*.tfvars.json
crash.log
crash.*.log
```

Exclude `*.tfvars` only if real parameter files may contain secrets or environment-specific information. Example variable files without secrets may be kept separately.

Credentials should be supplied through IAM roles, AWS profiles, or environment variables rather than committed variables. `.terraform.lock.hcl` should be retained and reviewed as a provider-dependency change.

## AWS Cost Considerations

Deploying this configuration can incur AWS charges, including:

- One or more billable Transit Gateway attachments
- Transit Gateway routing and data-processing charges
- Other network, compute, logging, or support costs added by future resources
- Cross-Availability-Zone or cross-region data charges if traffic crosses such boundaries

Transit Gateway and attachment hourly charges differ by AWS region and are subject to change. Consult the AWS pricing pages for the target region and review the AWS Cost Explorer and billing alerts before deployment.

No AWS resources should be treated as free, and planning-only execution does not create the billable infrastructure.

## Known Limitations

- VPC-side route-table entries to the Transit Gateway are not configured.
- End-to-end connectivity and isolation have not been verified.
- The project has not been deployed.
- Only one `/24` subnet is created per VPC.
- Subnets exist in only one Availability Zone.
- No route-table routes, EC2 instances, test workloads, internet gateways, NAT gateways, VPNs, or network endpoints are created.
- No Transit Gateway Flow Logs, VPC Flow Logs, CloudWatch alarms, or centralized monitoring are configured.
- No remote backend or state locking is configured.
- No CIDR overlap validation or address-planning automation is included.
- The repository contains no license file.

## Potential Improvements

- Add VPC route-table resources pointing each subnet to the Transit Gateway.
- Use separate route tables for a more explicit east-west segmentation model if required.
- Deploy subnets across two or more Availability Zones for higher availability.
- Add test instances or a controlled reachability-test mechanism.
- Enable VPC Flow Logs and Transit Gateway Flow Logs where supported.
- Configure AWS Config, CloudTrail, encryption, and organizational policies according to account requirements.
- Add a versioned S3 remote backend and state locking.
- Add variable validation for AWS regions and non-overlapping CIDR blocks.
- Publish useful Terraform outputs such as VPC IDs, subnet IDs, attachment IDs, and route-table IDs.
- Integrate CI checks for formatting, validation, `tflint`, security scanning, and a protected plan workflow.
- Add a destroy procedure and environment naming strategy for repeatable lifecycle management.

## Cleanup

Before deploying, review the plan carefully. After deployment, resources created by this configuration can be removed with:

```bash
terraform destroy
```

This command can delete billable infrastructure and network resources. In a team environment, require review and authorization before running it.

## License

No license is currently included in this repository. Add an appropriate license before others are permitted to reuse or distribute the project.
