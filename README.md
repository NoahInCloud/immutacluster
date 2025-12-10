# Immutacluster

> **Production-grade Kubernetes clusters managed entirely through Infrastructure as Code**

A GitOps-driven homelab demonstrating enterprise Kubernetes patterns: immutable infrastructure, declarative configuration, and zero manual modifications. Everything is code. Everything is version-controlled. Everything is reproducible.

## Philosophy

**The Golden Rule:** Never modify cluster resources directly. All changes must flow through Infrastructure as Code.

- **Terraform/Terragrunt** provisions infrastructure (Hetzner servers, DNS, Talos images)
- **ArgoCD** manages Kubernetes resources declaratively
- **Git commits** are the single source of truth

If we can't replicate everything from code, we've failed.

## Live Demo

**[etcd.me](https://etcd.me)** - Running on Hetzner Cloud

### Available Services
- [ArgoCD](https://argo.etcd.me) - GitOps dashboard
- [Keycloak](https://auth.etcd.me) - SSO & identity management
- [Grafana/Loki](https://loki.etcd.me) - Logs & monitoring
- [n8n](https://n8n.etcd.me) - Workflow automation
- [Uptime Kuma](https://uptime.etcd.me) - Service monitoring
- [Filestash](https://drive.etcd.me) - File management

## High Availability

This isn't just a hobby cluster. It's built for production resilience:

- **3 control plane nodes** with etcd quorum for HA
- **Self-healing workloads** via Kubernetes reconciliation
- **Automated failover** with Cilium Gateway API load balancing
- **GitOps drift correction** - ArgoCD continuously reconciles to desired state
- **Immutable infrastructure** - Talos Linux nodes managed entirely via API

## Technology Stack

### Infrastructure Layer
- **[Talos Linux](https://www.talos.dev/)** - Immutable, API-driven Kubernetes OS (no SSH, no shell)
- **[Hetzner Cloud](https://www.hetzner.com/cloud)** - Cost-effective European cloud provider
- **[Terraform](https://www.terraform.io/)** + **[Terragrunt](https://terragrunt.gruntwork.io/)** - Infrastructure provisioning with Stacks pattern
- **[Route53](https://aws.amazon.com/route53/)** - DNS management

### Kubernetes Platform
- **[Kubernetes v1.34.1](https://kubernetes.io/)** - Container orchestration
- **[Cilium v1.16.4](https://cilium.io/)** - eBPF-based networking with Gateway API v1.4.1
- **[ArgoCD](https://argo-cd.readthedocs.io/)** - GitOps continuous delivery with app-of-apps pattern
- **[cert-manager](https://cert-manager.io/)** - Automated TLS certificate management (Let's Encrypt)
- **[Longhorn](https://longhorn.io/)** - Distributed block storage for persistent volumes

### Security & Observability
- **[SOPS](https://github.com/getsops/sops)** + **[age](https://github.com/FiloSottile/age)** - Encrypted secrets stored safely in Git
- **[Keycloak](https://www.keycloak.org/)** - Enterprise SSO with OAuth2/OIDC
- **[CloudNativePG](https://cloudnative-pg.io/)** - PostgreSQL operator with automated backups
- **[Prometheus](https://prometheus.io/)** - Metrics collection
- **[Loki](https://grafana.com/oss/loki/)** + **[Grafana](https://grafana.com/)** - Log aggregation and visualization

## Project Structure

```
immutacluster/
├── terraform/                    # Infrastructure as Code
│   ├── modules/                  # Reusable Terraform modules
│   │   ├── cluster/              # Hetzner K8s cluster (Talos Linux)
│   │   └── dns/                  # Route53 DNS records
│   └── live/                     # Environment-specific configurations
│       └── immutacluster-nbg1-dc3/  # Production cluster (Nuremberg DC3)
│
├── argocd/                       # GitOps manifests
│   ├── base/                     # Shared Kubernetes manifests
│   │   ├── apps/                 # ArgoCD Applications (18 apps)
│   │   ├── resources/            # Raw Kubernetes resources
│   │   └── projects/             # ArgoCD projects
│   └── overlays/                 # Per-cluster configurations
│       └── immutacluster-nbg1-dc3/  # Production overlay with secrets
│
├── tasks/                        # Task automation (Taskfile)
│   ├── argocd/                   # ArgoCD operations
│   ├── terragrunt/               # Terraform operations
│   └── scripts/                  # Helper scripts
│
├── talos/                        # Talos configuration outputs
│   ├── kubeconfig               # Kubernetes access config
│   └── talosconfig              # Talos API access config
│
└── Taskfile.yaml                 # Main automation entrypoint
```

## Quick Start

### Prerequisites
```bash
# Install via devbox (recommended)
devbox shell

# Or install manually:
# - go-task, kubectl, helm, helmfile
# - talosctl, terraform, terragrunt
# - argocd, sops, age, jq, yq
```

### 1. Provision Infrastructure
```bash
# Creates Hetzner servers, configures Talos, bootstraps Kubernetes
task tg -- stack run apply terraform/live/immutacluster-nbg1-dc3
```

This single command:
- Provisions 3x CX33 nodes (4 vCPU, 8GB RAM each)
- Installs Talos Linux v1.12.0-beta.0
- Bootstraps Kubernetes v1.34.1 with etcd quorum
- Configures Cilium CNI, cert-manager, Longhorn storage
- Creates Route53 DNS records pointing to the cluster
- Outputs `kubeconfig` and `talosconfig` for cluster access

### 2. Bootstrap GitOps
```bash
# Generates SOPS-encrypted secrets, installs ArgoCD, deploys all apps
task argocd:bootstrap
```

This command:
- Creates namespaces
- Generates and encrypts secrets with SOPS
- Installs ArgoCD via Helmfile
- Applies the root-app (app-of-apps pattern)
- ArgoCD automatically syncs all 18 applications

### 3. Access Services
```bash
# Get ArgoCD admin password
task argocd:password

# Get Keycloak admin credentials
task argocd:keycloak-admin

# Access ArgoCD UI
open https://argo.etcd.me
```

## Architecture Patterns

### GitOps with App-of-Apps
ArgoCD manages everything through a single root application that provisions child applications. Changes to Git automatically sync to the cluster.

### Terragrunt Stacks
Infrastructure is organized into composable stacks. Each environment (dev/staging/prod) is a stack with its own configuration.

### Kustomize Overlays
Kubernetes manifests use a base + overlay pattern. Shared configuration lives in `base/`, environment-specific patches in `overlays/`.

### SOPS Encryption
Secrets are encrypted with age keys and stored in Git. ArgoCD decrypts them at deployment time using the KSOPS plugin.

### Gateway API
Modern ingress using Kubernetes Gateway API instead of legacy Ingress resources. Single Gateway with wildcard TLS, HTTPRoutes for each service.

### Operator Pattern
CloudNativePG and Keycloak operators manage databases and identity. Declarative resources, automated operations.

## Available Commands

```bash
# Show all available tasks
task

# Terraform operations
task tg -- stack run plan terraform/live/immutacluster-nbg1-dc3
task tg -- stack run apply terraform/live/immutacluster-nbg1-dc3
task tg -- stack run destroy terraform/live/immutacluster-nbg1-dc3

# ArgoCD operations
task argocd:bootstrap              # Initial cluster setup
task argocd:generate-secrets       # Generate SOPS-encrypted secrets
task argocd:password               # Get ArgoCD admin password
task argocd:keycloak-admin         # Get Keycloak credentials

# Cluster access
export KUBECONFIG=$PWD/talos/kubeconfig
kubectl get pods -A
talosctl --talosconfig talos/talosconfig dashboard
```

## Deployed Applications (18 total)

### Infrastructure
- **argocd** - GitOps controller with KSOPS plugin
- **argocd-image-updater** - Automated container updates
- **cilium-gateway** - Gateway API resources
- **cloudnative-pg** - PostgreSQL operator
- **keycloak-operator** - Identity management
- **postgres-cluster** - HA PostgreSQL cluster
- **reloader** - Auto-restart on config changes
- **cert-manager** - Let's Encrypt certificates

### Monitoring
- **loki-stack** - Log aggregation with Grafana
- **prometheus** - Metrics collection

### Applications
- **n8n** - Workflow automation (with OAuth2 proxy)
- **filestash** - File manager (with OAuth2 proxy)
- **uptime-kuma** - Uptime monitoring
- **playwright-mcp** - Browser automation server
- **landing** - Custom landing page

### Authentication
- **keycloak** - SSO for all services
- OAuth2 proxy integrations for protected apps

## Cluster Specifications

**Location:** Hetzner Nuremberg DC3 (nbg1-dc3)

**Control Plane:**
- 3x CX33 nodes (4 vCPU, 8GB RAM, 80GB NVMe)
- HA etcd quorum across all nodes
- Workloads scheduled on control planes (no separate workers)

**Networking:**
- Cilium CNI with eBPF datapath
- Gateway API v1.4.1 with TLSRoute support
- Hetzner Cloud LoadBalancer (91.98.5.86)
- Route53 DNS with health checks

**Storage:**
- Longhorn distributed block storage
- PostgreSQL backups to S3-compatible storage
- PersistentVolumeClaims for stateful applications

## Development

### Local Testing
```bash
# Create local k3d cluster
k3d cluster create -c k3d-cluster.yaml

# Test manifests locally
kubectl apply -k argocd/overlays/immutacluster-nbg1-dc3 --dry-run=client
```

### Secret Management
```bash
# Generate new secrets
task argocd:generate-secrets

# Encrypt with SOPS
sops -e -i argocd/overlays/immutacluster-nbg1-dc3/secrets.sops.yaml

# Decrypt to view
sops -d argocd/overlays/immutacluster-nbg1-dc3/secrets.sops.yaml
```

### Adding New Services

1. Create ArgoCD Application in `argocd/base/apps/`
2. Add overlay configuration in `argocd/overlays/immutacluster-nbg1-dc3/`
3. Create HTTPRoute for external access
4. Add Keycloak client if OAuth required
5. Commit to Git - ArgoCD syncs automatically

## Cost Optimization

**Monthly Infrastructure Cost:** ~€25/month

- 3x CX33 nodes: €21/month (€7 each)
- LoadBalancer: €5.45/month
- Route53: ~$0.50/month

For a production-grade HA Kubernetes cluster, this is remarkably cost-effective.

## Security Considerations

- **No SSH access** - Talos Linux is API-only, immutable
- **Secrets encrypted** - SOPS with age, never plaintext in Git
- **SSO enforced** - Keycloak OAuth2 for all services
- **TLS everywhere** - cert-manager with Let's Encrypt
- **Non-root containers** - Security Context Constraints enforced
- **Network policies** - Cilium network segmentation
- **RBAC** - Least privilege access control

## Disaster Recovery

**Complete cluster recreation from scratch:**
```bash
# 1. Destroy existing infrastructure
task tg -- stack run destroy terraform/live/immutacluster-nbg1-dc3

# 2. Recreate everything
task tg -- stack run apply terraform/live/immutacluster-nbg1-dc3
task argocd:bootstrap

# Result: Identical cluster in ~15 minutes
```

**Database backups:**
- PostgreSQL automated backups to S3 via CloudNativePG
- Point-in-time recovery enabled
- Backup retention: 30 days

## Documentation

- **Terraform README:** [terraform/README.md](terraform/README.md) - Detailed Terragrunt Stacks guide
- **CLAUDE.md:** [CLAUDE.md](CLAUDE.md) - IaC governance rules
- **Taskfile:** [Taskfile.yaml](Taskfile.yaml) - Available automation commands

## Contributing

This is a personal homelab project, but contributions are welcome:

1. Fork the repository
2. Create a feature branch
3. Make changes following the IaC philosophy
4. Test locally with k3d
5. Submit a pull request

## License

MIT License - See LICENSE file for details

## Acknowledgments

Built with:
- [Talos Linux](https://www.talos.dev/) - Amazing immutable OS for Kubernetes
- [ArgoCD](https://argo-cd.readthedocs.io/) - Best-in-class GitOps
- [Cilium](https://cilium.io/) - Revolutionary eBPF networking

Inspired by the DevOps and SRE communities.

---

**Philosophy:** If you can't deploy it from a Git commit, you don't really own your infrastructure.
