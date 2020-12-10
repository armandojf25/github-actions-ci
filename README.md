# GitHub Actions CI/CD Workflows

Collection of reusable CI/CD workflows for different stacks.

## Workflows

| Workflow | Stack | Features |
|----------|-------|----------|
| `node-ci.yml` | Node.js | Multi-version matrix, coverage |
| `php-ci.yml` | PHP/Symfony | MySQL service, PHPUnit |
| `python-ci.yml` | Python | Multi-version, pytest+coverage |
| `deploy-vps.yml` | Any | SSH deploy to VPS |
| `docker-build.yml` | Docker | Build & push on tags |

## Usage

Copy any workflow file to your project's `.github/workflows/` directory and configure the required secrets.

### Required Secrets
- **deploy-vps**: `VPS_HOST`, `VPS_USER`, `VPS_SSH_KEY`
- **docker-build**: `DOCKER_USERNAME`, `DOCKER_PASSWORD`
