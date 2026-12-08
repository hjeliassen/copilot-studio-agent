# Copilot ALM Starter

A lightweight ALM toolkit for Copilot Studio agents – GitHub Actions workflows, best practices, and deployment guidance.

## Overview

This repository provides everything you need to implement Application Lifecycle Management (ALM) for your Power Platform solutions, with a focus on Copilot Studio agents. It includes:

- 🚀 **GitHub Actions workflows** for export, build, and deployment
- 📁 **Recommended folder structure** for organizing solutions
- 📖 **Step-by-step guides** for common scenarios
- 🔧 **Reusable scripts** for automation

## Quick Start

1. **Use this template** – Click "Use this template" on GitHub
2. **Configure your runner** – Set up the WSL runner for the build and deploy workflow (see [Local Development](docs/local-development.md#running-build-and-deploy-on-wsl))
3. **Configure authentication** – Set up credentials for your Power Platform environments (see [Authentication Setup](docs/authentication.md))
4. **Export your solution** – Run the export pipeline to pull your agent from the dev environment
5. **Deploy** – Push to `main` to trigger deployment to downstream environments

> 💡 **New to ALM for Power Platform?** Start with the [Getting Started Guide](docs/getting-started.md).

## Repository Structure

| Folder | Description |
| -------- | ------------- |
| `.github/workflows/` | GitHub Actions workflows (export, build & deploy, PR validation) |
| `docs/` | Documentation and step-by-step guides |
| `scripts/` | Reusable PowerShell scripts |
| `solutions/` | Your Power Platform solutions (unpacked source) |
| `settings/` | Environment-specific deployment settings (per solution, per environment) |

## Pipelines

### GitHub Actions

| Workflow | Trigger | Description |
| ---------- | --------- | ------------- |
| `export-solution.yml` | Manual | Exports solution from dev environment and creates a PR |
| `build-and-deploy.yml` | Push to `main` | Builds and deploys solution to target environments |
| `validate-pr.yml` | Pull Request | Validates solution structure and runs checks |

## Prerequisites

- Power Platform environment(s) with Copilot Studio
- Service Principal / App Registration with appropriate permissions
- **GitHub** repository (this template)

## Documentation

| Guide | Description |
| ------- | ------------- |
| [Getting Started](docs/getting-started.md) | End-to-end setup for first-time users |
| [Authentication Setup](docs/authentication.md) | Federated credentials for GitHub Actions |
| [Building Copilot Studio Agents](docs/building-agents.md) | Best practices for agent development |
| [Environment Configuration](docs/environment-configuration.md) | Deployment settings, connection references, environment variables |
| [Local Development](docs/local-development.md) | Running commands locally and testing |
| [Troubleshooting](docs/troubleshooting.md) | Common issues and solutions |

## Environment Setup

### GitHub Actions (Workload Identity Federation)

We recommend using **federated credentials** (no secrets to manage):

1. Create an App Registration
2. Add federated credentials for GitHub Actions
3. Configure as Application User in Power Platform
4. Add variables to GitHub

See [Authentication Setup](docs/authentication.md) for detailed instructions.

#### Required GitHub Variables

| Variable | Description |
| ---------- | ------------- |
| `AZURE_CLIENT_ID` | Application (client) ID from App Registration |
| `AZURE_TENANT_ID` | Your tenant ID |

#### Environment Variables (per GitHub environment)

| Variable | Example | Description |
| ---------- | --------- | ------------- |
| `POWERPLATFORM_ENVIRONMENT_URL` | `https://yourorg-test.crm.dynamics.com` | Target environment URL |

## Contributing

Contributions are welcome! Please read our [Contributing Guide](CONTRIBUTING.md) before submitting a PR.

## License

This project is licensed under the MIT License – see the [LICENSE](LICENSE) file for details.
