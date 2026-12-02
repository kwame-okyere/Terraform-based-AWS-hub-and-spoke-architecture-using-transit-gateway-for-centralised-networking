# AWS Hub-and-Spoke Network with Terraform

## Overview

This project implements a hub-and-spoke network architecture
using AWS Transit Gateway (TGW) and Terraform.

The architecture is designed to provide centralised networking
between production, development and shared-services VPCs,
while maintaining routing isolation between production and
development environments.

The infrastructure is defined using reusable Terraform
expressions, variables, locals and for_each to reduce
duplication and improve maintainability.

## Architecture

```mermaid
flowchart TB
    P["Production VPC<br/>10.0.0.0/16"]
    D["Development VPC<br/>10.1.0.0/16"]
    S["Shared Services VPC<br/>10.2.0.0/16"]

    subgraph TGW["AWS Transit Gateway"]
        PA["Production Attachment"]
        DA["Development Attachment"]
        SA["Shared Services Attachment"]

        SR["Spokes Route Table"]
        SH["Shared Route Table"]

        PA -->|Association| SR
        DA -->|Association| SR
        SA -->|Association| SH

        PA -.->|Propagation| SH
        DA -.->|Propagation| SH
        SA -.->|Propagation| SR
    end

    P --- PA
    D --- DA
    S --- SA
```

### Network Addressing

| Environment | VPC CIDR | Subnet CIDR |
|---|---|---|
| Production | 10.0.0.0/16 | 10.0.1.0/24 |
| Development | 10.1.0.0/16 | 10.1.1.0/24 |
| Shared Services | 10.2.0.0/16 | 10.2.1.0/24 |

## Architectural Decisions

### Why Transit Gateway?

Transit Gateway provides a centralised routing architecture
that reduces the need for individual VPC peering connections
as the number of VPCs increases.

Unlike VPC peering, Transit Gateway supports transitive routing
and provides separate route tables for controlling network
segmentation.

This approach improves:

- Network scalability
- Centralised routing management
- Environment segmentation
- Infrastructure maintainability

Transit Gateway introduces additional costs and may not be
necessary for smaller networks with simple connectivity
requirements.

### Network Segmentation

Default Transit Gateway route table association and
propagation are disabled to provide explicit control over
routing behaviour.

Two Transit Gateway route tables are configured:

- Spokes route table
- Shared services route table

Each VPC attachment is explicitly associated with a route
table and configured to propagate its VPC routes into the
appropriate route table.

| VPC Attachment | Association | Propagation |
|---|---|---|
| Production | Spokes | Shared |
| Development | Spokes | Shared |
| Shared Services | Shared | Spokes |

### Intended Connectivity

| Source | Destination | Intended TGW Routing |
|---|---|---|
| Production | Shared Services | Allowed |
| Development | Shared Services | Allowed |
| Shared Services | Production | Allowed |
| Shared Services | Development | Allowed |
| Production | Development | Denied |
| Development | Production | Denied |

Production and development attachments use the spokes
route table, which receives routes from the shared-services
attachment but not from the production or development
attachments.

The shared-services attachment uses a separate route table
that receives routes from both production and development.

This design provides routing isolation between the spoke
environments at the Transit Gateway layer.

**Important:** The current implementation does not configure
VPC-side routes targeting the Transit Gateway. The connectivity
matrix therefore represents intended TGW routing behaviour,
not verified end-to-end connectivity.

## Terraform Implementation

The project uses the following Terraform features:

- Variables for configurable infrastructure inputs.
- Locals for reusable expressions and configuration values.
- for_each for managing multiple resource instances using
  stable map keys.
- Conditional expressions for route table selection.
- Resource references for implicit dependency management.
- Consistent resource naming and tagging.

Using for_each reduces resource duplication and allows
additional environments to be introduced through configuration
changes rather than duplicating resource blocks.

Stable map keys also help preserve resource identity when
other entries are added or removed.

## Repository Structure

| File | Purpose |
|---|---|
| main.tf | Infrastructure resource definitions |
| variables.tf | Input variable declarations |
| .terraform.lock.hcl | Provider version selections and checksums |
| .gitignore | Excludes local and sensitive Terraform artifacts |
| README.md | Project documentation |
| providers.tf | Terraform provider requirements and configuration |
## Prerequisites

- Terraform installed locally
- AWS CLI configured with appropriate credentials
- AWS permissions required for Terraform planning
- Git

## Usage

This project can be reviewed using a plan-only workflow.

### 1. Initialise Terraform

```bash
terraform init
```

### 2. Check formatting

```bash
terraform fmt -check
```

### 3. Validate the configuration

```bash
terraform validate
```

### 4. Generate an execution plan

```bash
terraform plan
```

Review the planned resource attributes, network addressing,
availability zones, attachment configuration and routing
relationships before considering deployment.

## Validation Results
### Proven live (23 October 2026)

This segmentation design was deployed to AWS (eu-north-1) with `terraform apply`
(18 resources), verified against the live AWS API, then destroyed the same day
to avoid cost.

Verification read the contents of each Transit Gateway route table:

```bash
aws ec2 search-transit-gateway-routes \
  --transit-gateway-route-table-id <route-table-id> \
  --filters "Name=state,Values=active" \
  --query 'Routes[].{cidr:DestinationCidrBlock,state:State}' --output table
```

| TGW route table | Read by | Routes learned (live) | Result |
|---|---|---|---|
| Spokes | prod, dev | `10.2.0.0/16` only | prod and dev reach shared services; no route to each other |
| Shared | shared services | `10.0.0.0/16`, `10.1.0.0/16` | shared services reach prod and dev |

Prod ↔ dev isolation comes from the **absence of a route**, not a deny rule:
prod and dev never propagate into the Spokes table they both read.

### Current version (plan-only)

Changes since the live deployment are limited to naming and portability
(tag fixes; subnet AZ now derived from `var.region`). The routing logic is unchanged.
The revised configuration was successfully checked using:

- terraform fmt -check
- terraform validate
- terraform plan

The execution plan produced:

```text
Plan: 18 to add, 0 to change, 0 to destroy.
```

### Planned Resources

| Resource | Quantity |
|---|---:|
| VPCs | 3 |
| Subnets | 3 |
| Transit Gateway | 1 |
| Transit Gateway VPC attachments | 3 |
| Transit Gateway route tables | 2 |
| Transit Gateway route table associations | 3 |
| Transit Gateway route table propagations | 3 |
| **Total** | **18** |

The plan was reviewed for:

- VPC and subnet CIDR allocations
- Subnet availability zone configuration
- Resource naming and tagging
- Transit Gateway configuration
- Attachment and route table relationships

The live proof above covered the Transit Gateway route tables; end-to-end traffic between instances was not tested.

## Security and Repository Hygiene

Terraform-generated files and potentially sensitive local
configuration are excluded from version control using
.gitignore.

```gitignore
*.tfvars
*tfstate*
.terraform/
*.edit
```

Terraform state files may contain sensitive infrastructure
information and should not be committed to Git.

The .terraform.lock.hcl file is committed to preserve
provider version selections and checksums across environments.

AWS credentials must not be hardcoded into Terraform
configuration or committed to the repository.

## Cost Considerations

Deploying this infrastructure may incur AWS charges,
particularly for:

- Transit Gateway attachment hours
- Transit Gateway data processing

Attachment charges can apply even when no network traffic
is being transferred.

Review current AWS pricing before deploying:

https://aws.amazon.com/transit-gateway/pricing/

The recommended workflow for reviewing this project is
plan-only unless deployment is explicitly required.

## Current Limitations

- VPC-side routes targeting the Transit Gateway are not
  currently configured.
- End-to-end traffic between instances has not been tested (the live proof covered TGW route tables only).
- The subnet configuration uses a single availability zone
  per VPC.
- Availability zone selection uses the configured region
  with a fixed availability zone suffix.
- Production-grade remote state management is not implemented.
- Network monitoring and automated connectivity testing
  are not implemented.

## Future Improvements

- Configure VPC-side routing to the Transit Gateway.
- Implement multi-availability-zone subnet architecture.
- Introduce secure remote state management.
- Implement automated connectivity and isolation testing.
- Add VPC Flow Logs and network monitoring.
- Introduce automated Terraform validation through CI/CD.

## Skills Demonstrated

- AWS VPC networking
- Transit Gateway architecture
- Hub-and-spoke network design
- Route table association and propagation
- Network segmentation
- CIDR allocation
- Infrastructure as Code with Terraform
- Terraform resource iteration and dependency management
- Terraform execution plan analysis
- Git branching and pull request workflows

## Disclaimer

This project is a learning and portfolio implementation
demonstrating AWS networking and Infrastructure as Code
principles. It is not presented as a production-ready
deployment.
