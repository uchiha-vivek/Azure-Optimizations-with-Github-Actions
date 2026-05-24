# GitHub Actions + Azure Deployment Optimization Playbook
**Stack: React / Vite + Node.js API → Azure Static Web Apps + Azure App Service**

---

## Table of Contents

1. [Root Cause: Storage Quota](#1-root-cause-storage-quota)
2. [Immediate Fixes — Do These First](#2-immediate-fixes--do-these-first)
3. [Artifact Management](#3-artifact-management)
4. [Cache Strategy](#4-cache-strategy)
5. [Workflow Trigger Optimization](#5-workflow-trigger-optimization)
6. [Concurrency & Duplicate Run Prevention](#6-concurrency--duplicate-run-prevention)
7. [Azure Static Web Apps — Specific Fixes](#7-azure-static-web-apps--specific-fixes)
8. [Azure App Service — Specific Fixes](#8-azure-app-service--specific-fixes)
9. [Node.js API — Build Optimization](#9-nodejs-api--build-optimization)
10. [React / Vite — Build Optimization](#10-react--vite--build-optimization)
11. [Complete Workflow Templates](#11-complete-workflow-templates)
12. [Storage Monitoring & Hygiene](#12-storage-monitoring--hygiene)
13. [Priority Checklist](#13-priority-checklist)

---

## 1. Root Cause: Storage Quota

### Why Deployments Are Failing

The **Actions and Packages storage** bar hitting `2 GB / 2 GB` is the smoking gun. When this quota fills:

- Artifact uploads fail silently or throw errors
- Caches cannot be saved, causing cache misses on every run
- Docker image pushes to GHCR fail
- The entire deployment step errors out, often with a misleading message

### What Consumes This Storage

| Source | Typical Size | Culprit? |
|---|---|---|
| Build artifacts (`dist/`, `build/`) | 10–200 MB each | Yes |
| `node_modules` uploaded accidentally | 200–600 MB each | **Big yes** |
| npm / pnpm caches | 100–500 MB | Yes |
| Vite `.cache` folders | 50–300 MB | Yes |
| Old workflow run logs | 10–50 MB | Moderate |
| GitHub Packages / GHCR images | 100 MB–2 GB | Yes if used |

> **Rule of thumb:** Every failed run that had an upload step still consumes storage unless the artifact was deleted or the upload was interrupted cleanly.

---

## 2. Immediate Fixes — Do These First

These steps free storage without touching your code.

### 2.1 Delete All Actions Caches

Navigate to each repo:

```
Repository → Actions → (left sidebar) Caches
```

Delete:
- All caches from closed/merged PRs
- All caches from deleted branches
- All caches older than 1 week
- All caches marked as `stale`

> **Expected savings: 200 MB – 1 GB per repo.**

### 2.2 Delete Old Workflow Artifacts

Navigate to each repo:

```
Repository → Actions → (click a workflow run) → Artifacts section → Delete
```

Do this for your top culprit repos: **Legacy-Parse**, **Ally-Custom-AI-Agent**, **SJ-Insurance**, **Eligibility-Insurance-Form**.

Alternatively, use GitHub CLI to bulk-delete:

```bash
# Install GitHub CLI first: https://cli.github.com
gh run list --repo your-org/repo-name --limit 100 --json databaseId \
  | jq '.[].databaseId' \
  | xargs -I {} gh run delete {} --repo your-org/repo-name
```

### 2.3 Set Global Artifact Retention

Go to:

```
Repository → Settings → Actions → General → Artifact and log retention
```

Change from `90 days` → `7 days` (or `3 days` for heavy repos).

Do this for **every repo** individually — there is no org-wide default on free plans.

---

## 3. Artifact Management

### 3.1 The Golden Rule — Only Upload Production Output

**Bad (uploads everything including node_modules):**

```yaml
- name: Upload Artifact
  uses: actions/upload-artifact@v4
  with:
    name: build
    path: .          # ❌ uploads the entire repo directory
```

**Good (uploads only the compiled output):**

```yaml
# For React/Vite
- name: Upload Vite Build
  uses: actions/upload-artifact@v4
  with:
    name: vite-dist
    path: dist/          # ✅ only the compiled assets
    retention-days: 3

# For Node.js API
- name: Upload API Build
  uses: actions/upload-artifact@v4
  with:
    name: api-build
    path: |
      dist/
      package.json
      package-lock.json
    retention-days: 3    # ✅ short retention prevents accumulation
```

### 3.2 Set `retention-days` on Every Upload Step

This is the single most important long-term fix. Add it to every `upload-artifact` step:

```yaml
- uses: actions/upload-artifact@v4
  with:
    name: my-artifact
    path: dist/
    retention-days: 3    # Deletes automatically after 3 days
```

> Without this, artifacts live for 90 days by default. For repos that deploy on every push to `main`, that's 90 × (average builds per day) artifacts sitting in storage.

### 3.3 Avoid Uploading Artifacts When Deploying in the Same Job

If your build and deploy happen in the same workflow, you do **not** need to upload an artifact at all. Only upload if a separate job needs to download it.

```yaml
# ❌ Unnecessary artifact when deploy is in the same job
jobs:
  build-and-deploy:
    steps:
      - run: npm run build
      - uses: actions/upload-artifact@v4   # pointless
        with:
          path: dist/
      - uses: azure/static-web-apps-deploy@v1  # deploys right here anyway

# ✅ Only use artifact if another job needs it
jobs:
  build:
    steps:
      - run: npm run build
      - uses: actions/upload-artifact@v4
        with:
          path: dist/
          retention-days: 3
  deploy:
    needs: build
    steps:
      - uses: actions/download-artifact@v4
      - uses: azure/static-web-apps-deploy@v1
```

---

## 4. Cache Strategy

### 4.1 Use `actions/setup-node` Built-in Cache (Recommended)

This is the cleanest, lowest-storage cache approach for Node.js projects:

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20
    cache: 'npm'         # Caches ~/.npm automatically, keyed to package-lock.json
```

This avoids the common mistake of manually caching `node_modules` (which is much larger and frequently stale).

### 4.2 What NOT to Cache

```yaml
# ❌ Never cache these — they are huge and frequently invalidated
- uses: actions/cache@v4
  with:
    path: node_modules      # Can be 300–600 MB — never cache this
    key: ...

- uses: actions/cache@v4
  with:
    path: .next             # Next.js cache — very large, use sparingly
    key: ...

- uses: actions/cache@v4
  with:
    path: dist              # Build output — don't cache, just rebuild
    key: ...
```

### 4.3 Correct Cache for Vite Projects

Vite has its own internal cache under `node_modules/.vite`. You don't need to cache it manually:

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20
    cache: 'npm'

- run: npm ci              # Always use ci, not install (cleaner, faster)
- run: npm run build       # Vite will use its internal cache automatically
```

### 4.4 Cache Key Best Practices

If you do need manual caching (e.g., for pnpm or a monorepo), key on the lockfile hash:

```yaml
- uses: actions/cache@v4
  with:
    path: ~/.pnpm-store
    key: pnpm-${{ runner.os }}-${{ hashFiles('**/pnpm-lock.yaml') }}
    restore-keys: |
      pnpm-${{ runner.os }}-
```

The `restore-keys` fallback ensures you get a partial cache hit rather than a full miss when the lockfile changes slightly.

---

## 5. Workflow Trigger Optimization

### 5.1 Stop Triggering on Every Push

**Bad (runs on every push to every branch):**

```yaml
on: [push]
```

**Good (only runs on pushes to main):**

```yaml
on:
  push:
    branches:
      - main
```

**For feature branches, use PRs instead:**

```yaml
on:
  push:
    branches:
      - main
  pull_request:
    branches:
      - main
    types: [opened, synchronize, reopened]
```

### 5.2 Path Filtering (Monorepo / Multi-Service)

If your repo contains both the React frontend and the Node.js API, use path filters to only trigger the relevant workflow:

```yaml
# Frontend workflow
on:
  push:
    branches:
      - main
    paths:
      - 'frontend/**'
      - '.github/workflows/frontend.yml'

# API workflow
on:
  push:
    branches:
      - main
    paths:
      - 'api/**'
      - '.github/workflows/api.yml'
```

This prevents the frontend workflow from running when you only change API code, and vice versa.

### 5.3 Disable PR Builds for Azure Static Web Apps (If Not Needed)

Azure Static Web Apps auto-creates staging environments for every PR. If you don't use preview environments, disable them:

```yaml
# In your Static Web Apps workflow, change this:
on:
  push:
    branches:
      - main
  pull_request:           # ❌ Remove this if you don't use PR previews
    types: [opened, synchronize, reopened, closed]
    branches:
      - main

# To just this:
on:
  push:
    branches:
      - main
```

Also, in the Azure portal → your Static Web App → Configuration → disable "PR preview environments" if not actively used.

---

## 6. Concurrency & Duplicate Run Prevention

### 6.1 Cancel Redundant Runs

If you push 3 commits quickly, you don't need 3 simultaneous deployments. Add `concurrency` to cancel the older ones:

```yaml
concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: true
```

- `github.workflow` = the workflow name (separates frontend vs API workflows)
- `github.ref` = the branch name (allows parallel runs on different branches)
- `cancel-in-progress: true` = kills the old run and uses the new commit

### 6.2 Protect Production Deployments

For production deployments, you may want to queue rather than cancel (so no push is skipped):

```yaml
concurrency:
  group: production-deploy
  cancel-in-progress: false   # Queue instead of cancel for production
```

### 6.3 Per-Job Concurrency

You can apply concurrency at the job level too, which is useful when build and deploy are separate jobs:

```yaml
jobs:
  deploy:
    concurrency:
      group: azure-deploy-${{ github.ref }}
      cancel-in-progress: true
```

---

## 7. Azure Static Web Apps — Specific Fixes

### 7.1 Correct Workflow Structure

The Azure Static Web Apps action handles both build and deploy in one step. Keep it lean:

```yaml
name: Deploy Frontend — Azure Static Web Apps

on:
  push:
    branches:
      - main

concurrency:
  group: swa-deploy
  cancel-in-progress: true

jobs:
  deploy:
    runs-on: ubuntu-latest
    name: Build and Deploy

    steps:
      - uses: actions/checkout@v4
        with:
          submodules: true
          lru-size: 0         # Prevents Git LFS storage issues

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - run: npm ci

      - name: Deploy to Azure Static Web Apps
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          action: upload
          app_location: "/"           # Root of your React/Vite project
          api_location: ""            # Leave empty if API is deployed separately
          output_location: "dist"     # Vite's default output folder
```

### 7.2 Close Stale PR Preview Environments

Unclosed PR environments accumulate and consume storage. Add a close job:

```yaml
  close_pull_request_job:
    if: github.event_name == 'pull_request' && github.event.action == 'closed'
    runs-on: ubuntu-latest
    name: Close Pull Request Job

    steps:
      - name: Close Pull Request
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          action: close
```

### 7.3 Fix Stale Deployment Tokens

If deployments are repeatedly failing with auth errors, your token may be stale:

1. Go to Azure Portal → Static Web Apps → your app
2. Click **Manage deployment token**
3. Click **Reset token**
4. Update the secret in GitHub: `Repository → Settings → Secrets → AZURE_STATIC_WEB_APPS_API_TOKEN`

### 7.4 Vite-Specific Configuration for Static Web Apps

Ensure your `vite.config.ts` has the correct base path:

```typescript
// vite.config.ts
export default defineConfig({
  base: '/',             // Must match your SWA routing config
  build: {
    outDir: 'dist',      // Must match output_location in workflow
    emptyOutDir: true,
  }
})
```

Add a `staticwebapp.config.json` at your repo root for client-side routing (required for React Router):

```json
{
  "navigationFallback": {
    "rewrite": "/index.html",
    "exclude": ["/images/*.{png,jpg,gif}", "/css/*", "/js/*"]
  }
}
```

---

## 8. Azure App Service — Specific Fixes

### 8.1 Correct Workflow Structure for Node.js API

```yaml
name: Deploy API — Azure App Service

on:
  push:
    branches:
      - main
    paths:
      - 'api/**'               # Only trigger on API changes

concurrency:
  group: app-service-deploy
  cancel-in-progress: false    # Queue deployments, don't skip

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'

      - name: Install dependencies
        run: npm ci --omit=dev    # ✅ Skip devDependencies in production

      - name: Build
        run: npm run build

      - name: Create deployment package
        run: |
          # Only zip what Azure needs — not the whole repo
          zip -r deployment.zip dist/ package.json package-lock.json \
            --exclude "*.test.*" \
            --exclude "*.spec.*" \
            --exclude "node_modules/.cache/*"

      - name: Deploy to Azure App Service
        uses: azure/webapps-deploy@v3
        with:
          app-name: ${{ secrets.AZURE_APP_NAME }}
          publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
          package: deployment.zip
```

### 8.2 Avoid Uploading `node_modules` in the Package

**Never zip `node_modules` for App Service deployment.** Azure App Service can run `npm install` on startup. Either:

**Option A — Let Azure install dependencies (simplest):**

```yaml
- name: Create deployment package
  run: zip -r deployment.zip . --exclude "node_modules/*" --exclude ".git/*"
```

Then in Azure Portal → App Service → Configuration → Application settings, add:

```
SCM_DO_BUILD_DURING_DEPLOYMENT = true
```

**Option B — Bundle only production deps (faster startup):**

```yaml
- run: npm ci --omit=dev
- run: npm run build
- name: Package for deployment
  run: |
    mkdir deploy
    cp -r dist deploy/
    cp package.json deploy/
    cp package-lock.json deploy/
    cd deploy && npm ci --omit=dev --ignore-scripts
    cd .. && zip -r deployment.zip deploy/
```

### 8.3 Use Publish Profile (Not Service Principal) for Simple Deploys

The publish profile is simpler to set up and rotate:

1. Azure Portal → App Service → **Download publish profile**
2. Copy the XML content
3. GitHub → Repository → Settings → Secrets → New secret
4. Name: `AZURE_WEBAPP_PUBLISH_PROFILE`, value: the XML content

### 8.4 Set Node Version on Azure App Service

Mismatch between local Node version and Azure's default causes silent failures. Set it explicitly:

In Azure Portal → App Service → Configuration → General settings:
```
Stack: Node
Major version: 20 LTS
```

Or add a `.nvmrc` or `engines` field in `package.json`:

```json
{
  "engines": {
    "node": ">=20.0.0"
  }
}
```

---

## 9. Node.js API — Build Optimization

### 9.1 Always Use `npm ci` Instead of `npm install`

```yaml
# ❌ Slow, can modify package-lock.json, inconsistent
- run: npm install

# ✅ Fast, reproducible, respects lockfile exactly
- run: npm ci
```

### 9.2 Skip Dev Dependencies in Production

```yaml
# Install ALL deps for build step (if devDeps are needed for build/compile)
- run: npm ci

# Then rebuild node_modules with only prod deps for packaging
- run: npm ci --omit=dev
```

Or install prod-only in one step if your build tools are only used locally:

```yaml
- run: npm ci --omit=dev    # Only if you don't need TypeScript/ESLint in CI
```

### 9.3 TypeScript Build Best Practices

```yaml
- name: Type check
  run: npx tsc --noEmit      # Validate types without emitting files

- name: Build
  run: npm run build         # Should run: tsc -p tsconfig.json

- name: Verify build output
  run: |
    if [ ! -d "dist" ]; then
      echo "Build failed — dist/ directory not found"
      exit 1
    fi
```

---

## 10. React / Vite — Build Optimization

### 10.1 Fast CI Build Setup

```yaml
- uses: actions/setup-node@v4
  with:
    node-version: 20
    cache: 'npm'

- run: npm ci

- name: Build
  run: npm run build
  env:
    NODE_ENV: production
    VITE_API_URL: ${{ secrets.VITE_API_URL }}   # Inject env vars at build time
```

### 10.2 Vite Environment Variables in CI

Vite only exposes variables prefixed with `VITE_` to the client. Set them as GitHub secrets and pass them in the build step:

```yaml
- name: Build
  run: npm run build
  env:
    VITE_API_URL: ${{ secrets.VITE_API_URL }}
    VITE_APP_ENV: production
```

### 10.3 Avoid Caching Build Output

```yaml
# ❌ Don't cache dist/ — just rebuild it. It's fast with Vite.
- uses: actions/cache@v4
  with:
    path: dist/
    key: ...

# ✅ Only cache the npm download cache
- uses: actions/setup-node@v4
  with:
    cache: 'npm'
```

### 10.4 Build Size Reporting (Optional but Useful)

Add this after the build to track bundle size over time:

```yaml
- name: Report bundle size
  run: |
    echo "## Build Output" >> $GITHUB_STEP_SUMMARY
    du -sh dist/ >> $GITHUB_STEP_SUMMARY
    echo "" >> $GITHUB_STEP_SUMMARY
    ls -lh dist/assets/ >> $GITHUB_STEP_SUMMARY
```

---

## 11. Complete Workflow Templates

### 11.1 React/Vite → Azure Static Web Apps

```yaml
name: Frontend — Azure Static Web Apps

on:
  push:
    branches:
      - main
    paths:
      - 'frontend/**'
      - '.github/workflows/frontend-deploy.yml'
  pull_request:
    types: [opened, synchronize, reopened, closed]
    branches:
      - main
    paths:
      - 'frontend/**'

concurrency:
  group: swa-${{ github.ref }}
  cancel-in-progress: true

jobs:
  build_and_deploy:
    if: github.event_name == 'push' || (github.event_name == 'pull_request' && github.event.action != 'closed')
    runs-on: ubuntu-latest
    name: Build and Deploy

    steps:
      - uses: actions/checkout@v4
        with:
          submodules: true

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: 'npm'
          cache-dependency-path: frontend/package-lock.json

      - name: Install
        run: npm ci
        working-directory: frontend

      - name: Deploy
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          repo_token: ${{ secrets.GITHUB_TOKEN }}
          action: upload
          app_location: "frontend"
          output_location: "dist"
        env:
          VITE_API_URL: ${{ secrets.VITE_API_URL }}

  close_pr:
    if: github.event_name == 'pull_request' && github.event.action == 'closed'
    runs-on: ubuntu-latest
    name: Close PR Environment

    steps:
      - name: Close Pull Request
        uses: Azure/static-web-apps-deploy@v1
        with:
          azure_static_web_apps_api_token: ${{ secrets.AZURE_STATIC_WEB_APPS_API_TOKEN }}
          action: close
```

### 11.2 Node.js API → Azure App Service

```yaml
name: API — Azure App Service

on:
  push:
    branches:
      - main
    paths:
      - 'api/**'
      - '.github/workflows/api-deploy.yml'

concurrency:
  group: app-service-production
  cancel-in-progress: false

env:
  NODE_VERSION: '20'
  ARTIFACT_NAME: 'api-build'

jobs:
  build:
    runs-on: ubuntu-latest
    name: Build API

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-node@v4
        with:
          node-version: ${{ env.NODE_VERSION }}
          cache: 'npm'
          cache-dependency-path: api/package-lock.json

      - name: Install all deps (build needs devDeps)
        run: npm ci
        working-directory: api

      - name: Build
        run: npm run build
        working-directory: api

      - name: Prune to production deps only
        run: npm ci --omit=dev
        working-directory: api

      - name: Upload build artifact
        uses: actions/upload-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}
          path: |
            api/dist/
            api/package.json
            api/package-lock.json
          retention-days: 3         # ✅ Auto-cleanup

  deploy:
    needs: build
    runs-on: ubuntu-latest
    name: Deploy to Azure
    environment: production         # Enables deployment protection rules

    steps:
      - name: Download artifact
        uses: actions/download-artifact@v4
        with:
          name: ${{ env.ARTIFACT_NAME }}
          path: ./release

      - name: Install production dependencies
        run: npm ci --omit=dev
        working-directory: release

      - name: Deploy to Azure App Service
        uses: azure/webapps-deploy@v3
        with:
          app-name: ${{ secrets.AZURE_APP_NAME }}
          publish-profile: ${{ secrets.AZURE_WEBAPP_PUBLISH_PROFILE }}
          package: release/
```

---

## 12. Storage Monitoring & Hygiene

### 12.1 Check Storage Usage Regularly

Navigate to:
```
GitHub → Settings (org or personal) → Billing → Actions and Packages
```

Watch for the bar approaching 2 GB. At ~1.5 GB, clean up caches proactively.

### 12.2 Automated Cache Cleanup via GitHub CLI (Run Monthly)

Save this as a local script and run it when needed:

```bash
#!/bin/bash
# cleanup-gh-caches.sh
REPOS=("your-org/Legacy-Parse" "your-org/Ally-Custom-AI-Agent" "your-org/SJ-Insurance")

for repo in "${REPOS[@]}"; do
  echo "Cleaning caches for $repo..."
  gh cache list --repo "$repo" --limit 100 --json id \
    | jq '.[].id' \
    | xargs -I {} gh cache delete {} --repo "$repo"
done
echo "Done."
```

### 12.3 Add `retention-days` to Every Existing Workflow

Do a global find-and-replace in your `.github/workflows/` folder:

Find all `upload-artifact` steps that don't have `retention-days` and add it. A quick check:

```bash
grep -r "upload-artifact" .github/workflows/ | grep -v "retention-days"
```

Any line returned is a workflow that needs `retention-days: 3` added.

### 12.4 GitHub Packages Cleanup

If you've pushed Docker images or npm packages to GitHub Packages:

```
Repository → Packages → (select package) → Package settings → Delete old versions
```

For GHCR (GitHub Container Registry), delete unused image tags via the UI or:

```bash
# List package versions
gh api /user/packages/container/your-image-name/versions

# Delete a specific version
gh api --method DELETE /user/packages/container/your-image-name/versions/{version_id}
```

---

## 13. Priority Checklist

Work through this list in order for the fastest impact:

### Phase 1 — Stop the Bleeding (Today)

- [ ] Delete all Actions caches from culprit repos (Legacy-Parse first)
- [ ] Delete old workflow artifacts from all repos
- [ ] Set artifact retention to 7 days in every repo's Settings → Actions
- [ ] Rotate stale Azure Static Web Apps deployment token if builds are auth-failing

### Phase 2 — Prevent Recurrence (This Week)

- [ ] Add `retention-days: 3` to every `upload-artifact` step
- [ ] Change `on: [push]` to `on: push: branches: [main]` in every workflow
- [ ] Add `concurrency` block to every deploy workflow
- [ ] Remove accidental `node_modules` or `.` paths from artifact uploads
- [ ] Replace `npm install` with `npm ci` everywhere

### Phase 3 — Long-term Optimization (This Sprint)

- [ ] Split workflows by path (frontend vs API changes)
- [ ] Add `close_pull_request_job` to all Static Web Apps workflows
- [ ] Disable PR preview environments in Azure if not actively used
- [ ] Set Node.js version explicitly in Azure App Service configuration
- [ ] Add `NODE_ENV: production` to all build steps
- [ ] Run monthly cache cleanup script

---

*Playbook version 1.0 — React/Vite + Node.js API on Azure Static Web Apps + Azure App Service*

Vivek Sharma (Technical Co-Founder Ally Solutions)