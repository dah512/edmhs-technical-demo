# Docker Authentication Setup

This guide shows how to authenticate Docker builds with PyPI and npm for accessing private or public packages.

## 1. GitHub Actions Secrets Setup

Add these secrets to your GitHub repository at **Settings → Secrets and variables → Actions:**

### PyPI Token
1. Create an account at https://pypi.org
2. Generate a token at https://pypi.org/manage/account/tokens/
3. Add as secret: `PYPI_API_TOKEN`

### npm Token
1. Create an account at https://www.npmjs.com
2. Generate a token at https://www.npmjs.com/settings/~/tokens
3. Add as secret: `NPM_TOKEN`

Both workflows use `GITHUB_TOKEN` automatically (no setup needed).

## 2. Docker Builds with Tokens (docker-compose)

### Local Development

Pass tokens as build args in `.env`:

```bash
# .env
PYPI_TOKEN=pypi-AgEIcHlwaS5vcmc...  # optional for private packages
NPM_TOKEN=npm_1a2b3c4d5e6f7g8h9i0j...  # optional for private packages
```

Then run:
```bash
docker-compose up --build
```

Tokens are **not persisted** in the final image — they're only used during `RUN` commands.

### CI/CD (GitHub Actions)

In your workflow, pass secrets to `docker build`:

```yaml
- name: Build Backend
  run: |
    docker build \
      --build-arg PYPI_TOKEN=${{ secrets.PYPI_API_TOKEN }} \
      -t myapp-backend ./backend

- name: Build Frontend
  run: |
    docker build \
      --build-arg NPM_TOKEN=${{ secrets.NPM_TOKEN }} \
      -t myapp-frontend ./frontend
```

## 3. Accessing Published Packages

### Using bmc-platform-backend from PyPI

In your project's `requirements.txt`:

```
bmc-platform-backend==0.1.0
```

Or with pip:

```bash
pip install bmc-platform-backend
```

### Using @dah512/bmc-platform-frontend from npm

In your `package.json`:

```json
{
  "dependencies": {
    "@dah512/bmc-platform-frontend": "^0.1.0"
  }
}
```

Or with npm:

```bash
npm install @dah512/bmc-platform-frontend
```

For private npm packages, create `~/.npmrc`:

```
//registry.npmjs.org/:_authToken=npm_1a2b3c4d5e6f7g8h9i0j...
```

### Using Docker Images from GHCR

```bash
docker pull ghcr.io/dah512/edmhs-technical-demo-backend:v0.1.0
docker pull ghcr.io/dah512/edmhs-technical-demo-frontend:v0.1.0
```

Or in docker-compose:

```yaml
services:
  backend:
    image: ghcr.io/dah512/edmhs-technical-demo-backend:v0.1.0
  frontend:
    image: ghcr.io/dah512/edmhs-technical-demo-frontend:v0.1.0
```

## 4. Security Best Practices

- **Never commit tokens** to git. Use `.env` (git-ignored) for local development.
- **Use build secrets** in GitHub Actions instead of plain `--build-arg` when possible.
- **Clean up tokens** in Dockerfile (e.g., `RUN rm -f ~/.npmrc` removes npm credentials after install).
- **Set package.json `private: false`** for public npm packages.
- **Use minimal images** (alpine, slim) to reduce surface area.
