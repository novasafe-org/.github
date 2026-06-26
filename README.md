# NovaSafe Organization — `.github`

Central hub for **novasafe-org**: default issue templates, org profile, and deployment overview.

**Repository:** [github.com/novasafe-org/.github](https://github.com/novasafe-org/.github)

Issue templates here apply to **all org repos** that do not define their own `.github/ISSUE_TEMPLATE/`. Keep templates **only in this repo** — do not copy into `novasafe-backend`, `novasafe-app-v2`, etc.

---

## Issue templates (single source of truth)

**New issue** in any NovaSafe repo → choose a template from this org defaults.

### Planning hierarchy

| Template | Title prefix | Labels |
|----------|--------------|--------|
| Epic | `[EPIC]` | `epic`, `status:backlog` |
| Story | `[STORY]` | `story`, `status:backlog` |
| Task | `[TASK]` | `subtask`, `status:backlog` |

### Delivery

| Template | Title prefix | Labels | Release bump |
|----------|--------------|--------|--------------|
| Feature | `[FEATURE]` | `type:feature` | Minor |
| Bug | `[BUG]` | `type:fix` | Patch |
| Hotfix | `[HOTFIX]` | `type:fix`, `hotfix` | Patch |
| Breaking change | `[BREAKING]` | `type:breaking` | Major |
| Performance | `[PERF]` | `type:perf` | Patch |
| Chore | `[CHORE]` | `type:chore` | Skip |
| Documentation | `[DOCS]` | `type:chore` | Skip |

### Investigation & security

| Template | Title prefix | Labels |
|----------|--------------|--------|
| Research | `[RESEARCH]` | `research` |
| Security | `[SECURITY]` | `security` |
| Audit | `[AUDIT]` | `audit` |

**Files:** `.github/ISSUE_TEMPLATE/*.yml`

**Workflow:** [PROJECT_SETUP](https://github.com/novasafe-org/novasafe-deployment/blob/master/docs/PROJECT_SETUP.md) · [Issue hierarchy](https://github.com/novasafe-org/novasafe-deployment/blob/master/docs/ISSUE_HIERARCHY.md) · [Versioning](https://github.com/novasafe-org/novasafe-deployment/blob/master/docs/versioning.md)

### Where to file issues

| Purpose | Repository |
|---------|------------|
| Product backlog, security audit, API work | `novasafe-backend` |
| Deployment / infra / nginx | `novasafe-deployment` |
| App-specific bugs | respective app repo |

After creation, add the issue to **GitHub Project #1** and set Priority, Module, Work Type on the board.

---

## Deployment status

Production: **VPS + Docker Compose + nginx** (Cloudflare TLS). Images: **GHCR** `ghcr.io/novasafe-org/*`.

### Public services

| Service | URL | Image | Compose path (server) | CI / deploy |
|---------|-----|-------|----------------------|-------------|
| Marketing landing | https://novasafe.io | `novasafe-landing-v2:latest` | `/opt/novasafe-deployment/marketing/landing/` | `novasafe-landing-v2` docker-build |
| Auth (start) | https://start.novasafe.io | `novasafe-auth-v2:latest` | `/opt/novasafe-deployment/platform/auth/` | `novasafe-auth-v2` docker-build |
| Web vault (app) | https://app.novasafe.io | `novasafe-app-v2:latest` | `/opt/novasafe-deployment/platform/app/` | `novasafe-app-v2` docker-build |
| Mobile API | https://mobile-api.novasafe.io | `novasafe-mobile-vault:latest` | `/opt/novasafe-deployment/mobile-api/` | `novasafe-backend` mobile-api-deploy |
| Admin API | https://admin-api.novasafe.io | `novasafe-admin-api:latest` | `/opt/novasafe-deployment/platform/admin-api/` | `novasafe-backend` admin-api-deploy |
| Mobile app landing | https://mobile.novasafe.io | `novasafe-app-landing-page:latest` | `/opt/novasafe-deployment/marketing/mobile-landing/` | mobile-app-landing workflow |

### Automation pipeline (ticket → ship)

| Step | Trigger | Result |
|------|---------|--------|
| 1 | Issue labeled `status:in-progress` (Project → In Progress) | Branch `ticket/{n}-{slug}` + draft PR |
| 2 | PR merged to `main` / `master` | Semver bump from `type:*` labels, tag, GitHub Release |
| 3 | Push to default branch | Docker build → GHCR → deploy workflows |

Reusable workflows live in **novasafe-deployment** (`ticket-create-branch.yml`, `release-on-merge.yml`).

**Status:** Ticket automation and release workflows are in local repos — **push to GitHub** to activate. See [novasafe-deployment](https://github.com/novasafe-org/novasafe-deployment).

### Legacy / v1 (being replaced)

| Service | Image | Notes |
|---------|-------|--------|
| Landing v1 | `novasafe-landing:latest` | Superseded by `novasafe-landing-v2` |
| Auth v1 | `novasafe-auth:latest` | Superseded by `novasafe-auth-v2` |
| App v1 | `novasafe-app:latest` | Superseded by `novasafe-app-v2` |

### Repos without production deploy yet

| Repository | Role |
|------------|------|
| `novasafe-extension` | Browser extension (MV3) — not in org GHCR deploy matrix yet |
| `novasafe-admin-panel` | Admin UI — local / pending org repo |
| `novasafe-native-app` | React Native shell |
| `novasafe-capacitor-app` | Mobile hybrid (not in org repo list) |

### Branch protection (recommended)

Protect `main` / `master` on all deploy repos: require PR, 1 approval, block force-push. Details: [novasafe-deployment docs](https://github.com/novasafe-org/novasafe-deployment).

---

## Maintaining templates

Edit YAML files in **this repo** only:

```bash
cd v2/default-org-repo   # local clone of novasafe-org/.github
# edit .github/ISSUE_TEMPLATE/*.yml
git add .github/ISSUE_TEMPLATE/
git commit -m "Update issue templates"
git push origin master
```

Do **not** run per-repo template copies. App repos should have **no** `.github/ISSUE_TEMPLATE/` folder (org defaults apply).

---

## Links

- Website: https://novasafe.io
- Org: https://github.com/novasafe-org
- Project board: GitHub Projects → **NovaSafe - Zero-knowledge Password Vault**
- Deployment repo: https://github.com/novasafe-org/novasafe-deployment
