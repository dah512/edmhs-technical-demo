# Publishing bmc-platform

This project publishes three components:
- **Backend** (Python) → PyPI
- **Frontend** (JavaScript) → npm
- **Docker images** → GitHub Container Registry (GHCR)

## Setup

### 1. PyPI Publishing (Backend)

1. Create a PyPI account at https://pypi.org
2. Create a token at https://pypi.org/manage/account/tokens/
3. Store the token in your GitHub repository settings:
   - Go to **Settings → Secrets and variables → Actions**
   - Create secret `PYPI_API_TOKEN`

**Trigger:** Push a tag starting with `backend-v`, e.g.:
```bash
git tag backend-v0.1.0
git push origin backend-v0.1.0
```

### 2. npm Publishing (Frontend)

1. Create an npm account at https://www.npmjs.com
2. Create a token at https://www.npmjs.com/settings/~/tokens
3. Store it in your GitHub repository settings as `NPM_TOKEN`

The frontend will also publish to GitHub Packages automatically using `GITHUB_TOKEN`.

**Trigger:** Push a tag starting with `frontend-v`, e.g.:
```bash
git tag frontend-v0.1.0
git push origin frontend-v0.1.0
```

### 3. Docker Image Publishing (GHCR)

Uses `GITHUB_TOKEN` automatically (no additional setup needed).

**Trigger:** 
- Push tags matching `v*` (e.g., `v0.1.0`)
- Push to `main` branch

Both backend and frontend images are published with tags:
- `main` (on branch push)
- `0.1.0` (on tag `v0.1.0`)
- Git SHA (short commit hash)

## Example Release Workflow

```bash
# 1. Update versions in backend/pyproject.toml and frontend/package.json
# 2. Commit changes
git commit -m "Bump version to 0.1.0"

# 3. Tag for backend PyPI
git tag backend-v0.1.0
git push origin backend-v0.1.0

# 4. Tag for frontend npm
git tag frontend-v0.1.0
git push origin frontend-v0.1.0

# 5. Tag for Docker images (both)
git tag v0.1.0
git push origin v0.1.0
```

## Verify Packages

- **PyPI:** https://pypi.org/project/bmc-platform-backend/
- **npm:** https://www.npmjs.com/package/@dah512/bmc-platform-frontend
- **GHCR:** https://github.com/dah512/edmhs-technical-demo/pkgs/container/edmhs-technical-demo-backend and frontend
