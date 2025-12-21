# majestic-devops

Infrastructure-as-Code and DevOps tools. Includes 1 agent and 8 skills.

## Installation

```bash
claude /plugin install majestic-devops
```

## Overview

AI-powered assistance for infrastructure provisioning and DevOps workflows:

- **OpenTofu/Terraform** - Infrastructure-as-Code patterns
- **Cloud Providers** - DigitalOcean, Hetzner Cloud, Cloudflare
- **Cloudflare Workers** - Workers, Pages, D1, R2, KV with Wrangler
- **Backblaze B2** - Cloud storage with B2 CLI and S3-compatible API
- **1Password CLI** - Secret management integration
- **cloud-init** - VM provisioning configurations
- **Security Review** - IaC security scanning

## Quick Start

```
Help me set up infrastructure for my Rails app on DigitalOcean
```

Claude will create:
- `providers.tf` - Provider configuration
- `main.tf` - Core infrastructure resources
- `variables.tf` - Input variables
- `outputs.tf` - Output values
- `Makefile` - Automation commands

## Skills

| Skill | Description |
|-------|-------------|
| `opentofu-coder` | Write Infrastructure-as-Code with OpenTofu/Terraform |
| `1password-cli-coder` | Integrate 1Password CLI for secret management |
| `backblaze-coder` | Manage Backblaze B2 Cloud Storage |
| `cloud-init-coder` | Write cloud-init configurations for VM provisioning |
| `cloudflare-coder` | Provision Cloudflare infrastructure (DNS, WAF, SSL) |
| `digitalocean-coder` | Provision DigitalOcean infrastructure |
| `hetzner-coder` | Provision Hetzner Cloud infrastructure |
| `wrangler-coder` | Develop Cloudflare Workers and Pages |

## Agents

| Agent | Description |
|-------|-------------|
| `infra-security-review` | Review IaC for security vulnerabilities and misconfigurations |

## Usage Examples

### Create Infrastructure on DigitalOcean

```
Set up a production stack on DigitalOcean with:
- VPC for network isolation
- Droplet with Docker
- Managed PostgreSQL
- Firewall rules
```

### Create Infrastructure on Hetzner

```
Set up a cost-effective production stack on Hetzner with:
- ARM64 servers for best price/performance
- Private network
- Load balancer with health checks
```

### Configure Cloudflare Zone

```
Set up my domain on Cloudflare with:
- Strict SSL/TLS mode
- WAF with managed rulesets
- Cache rules for static assets
```

### Create Cloudflare Worker

```
Create a Cloudflare Worker API with:
- D1 database for users
- KV for caching
- Multi-environment config
```

### Set Up Backblaze B2 Storage

```
Set up Backblaze B2 storage with:
- Private bucket for user uploads
- Public bucket for static assets
- Lifecycle rules for cost optimization
```

### Security Review

```
Review my infrastructure code for security issues
```

## Prerequisites

### OpenTofu or Terraform

```bash
# macOS
brew install opentofu

# Linux
curl -fsSL https://get.opentofu.org/install-opentofu.sh | sh
```

### Cloud Provider Credentials

```bash
# DigitalOcean
export DIGITALOCEAN_TOKEN="your-token"

# Hetzner
export HCLOUD_TOKEN="your-token"

# Cloudflare
export CLOUDFLARE_API_TOKEN="your-api-token"

# Backblaze B2
export B2_APPLICATION_KEY_ID="your-key-id"
export B2_APPLICATION_KEY="your-application-key"
```

### Wrangler CLI (Cloudflare Workers)

```bash
npm install -g wrangler
wrangler login
```

### 1Password CLI (optional)

```bash
brew install 1password-cli
op signin
```

## Project Structure

The plugin follows a workspace/stack directory pattern:

```
infrastructure/
├── Makefile                    # Automation commands
├── .op.env                     # 1Password secret references
├── providers.tf                # Shared provider config
├── production/
│   └── core/                   # Production infrastructure
│       ├── main.tf
│       ├── variables.tf
│       └── outputs.tf
└── staging/
    └── core/                   # Staging infrastructure
```

---

[[Home]] | [[Getting-Started]] | [[majestic-engineer]]
