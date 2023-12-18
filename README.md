# infra-blueprint

Infrastructure-as-code modules for building production-grade Kubernetes clusters on AWS. Uses Terraform and Helm to provision and configure complete platform infrastructure.

## Overview

Standing up production Kubernetes infrastructure involves networking, cluster provisioning, IAM, secrets management, monitoring, and security policies. Infra-blueprint provides reusable Terraform modules that compose these into a complete, opinionated platform.

## Structure

```
aws/            - AWS-specific Terraform modules
platform/       - Kubernetes platform layer (Helm charts, policies)
makefiles/      - Reusable Makefile includes
bin/            - Helper scripts
docs/           - Documentation
tests/          - Infrastructure tests (Terratest)
charts.json     - Helm chart version manifest
makefile        - Top-level orchestration
```

## What It Provisions

- **VPC networking** — subnets, NAT gateways, security groups, NACLs
- **EKS cluster** — managed control plane, node groups, IRSA
- **Load balancing** — ALB/NLB ingress controllers
- **Secret management** — External Secrets Operator with AWS KMS/SSM
- **Observability** — Prometheus, Grafana, Loki, alerting rules
- **Security** — Network policies, Pod Security Standards, OPA Gatekeeper
- **CI/CD** — ArgoCD for GitOps-based deployments

## Getting Started

### Prerequisites

- Terraform 1.5+
- AWS CLI configured
- kubectl
- Helm 3+

### Deploy

```bash
# Initialize
make init

# Plan
make plan ENV=staging

# Apply
make apply ENV=staging

# Deploy platform components
make platform ENV=staging
```

### Module usage

```hcl
# main.tf
module "cluster" {
  source = "./aws/eks"

  environment = "staging"
  region      = "us-east-1"
  vpc_id      = module.network.vpc_id

  node_groups = {
    general = {
      instance_type = "m5.large"
      min_size      = 3
      max_size      = 10
    }
  }
}

module "network" {
  source = "./aws/vpc"

  cidr        = "10.0.0.0/16"
  environment = "staging"
}
```

## Environments

| Environment | Purpose | Account |
|---|---|---|
| `dev` | Development and testing | `111111111111` |
| `staging` | Pre-production | `222222222222` |
| `production` | Production traffic | `333333333333` |

Each environment is managed via separate Terraform state files and AWS accounts.

## Testing

```bash
make test        # run Terratest integration tests
make validate    # validate Terraform with tfvalidate
make lint        # run tflint and checkov
```

## Documentation

See `docs/` for architecture diagrams, runbooks, and module documentation.

## License

MIT
