# RAKEZ AI — Deployment & Operations Guide

> **Version:** 0.9.1-rakez  
> **Base:** Open WebUI 0.9.1  
> **Last updated:** 2026-04-23

---

## Prerequisites (all environments)

| Tool | Version | Notes |
|------|---------|-------|
| Docker Desktop | 4.x+ | For local builds |
| Node.js | 22.x | `nvm use 22` |
| Python | 3.11.x | Backend only |
| Azure CLI | 2.60+ | Azure deploys only |
| Git | Any | Required |

### Azure-specific requirements
- Azure Container Registry (ACR) — Standard or Premium tier
- Azure Container Apps environment with a persistent storage volume (Azure Files)
- A Storage Account with a file share for persistent data

---

## 1. New Deploy — Azure Container Apps

### 1.1 One-time infrastructure setup

```bash
# Variables — adjust to your environment
RESOURCE_GROUP="rakez-rg"
LOCATION="uaenorth"
ACR_NAME="rakezdocker"              # must be globally unique, lowercase, no hyphens
APP_NAME="rakez-ai"
ENV_NAME="rakez-env"
STORAGE_ACCOUNT="rakezdatastorage"
SHARE_NAME="rakez-data"

# Create resource group
az group create --name $RESOURCE_GROUP --location $LOCATION

# Create ACR
az acr create \
  --resource-group $RESOURCE_GROUP \
  --name $ACR_NAME \
  --sku Standard \
  --admin-enabled true

# Create storage account + file share for persistent data
az storage account create \
  --name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION \
  --sku Standard_LRS

az storage share create \
  --account-name $STORAGE_ACCOUNT \
  --name $SHARE_NAME

# Create Container Apps environment
az containerapp env create \
  --name $ENV_NAME \
  --resource-group $RESOURCE_GROUP \
  --location $LOCATION

# Link the file share to the environment
STORAGE_KEY=$(az storage account keys list \
  --account-name $STORAGE_ACCOUNT \
  --resource-group $RESOURCE_GROUP \
  --query "[0].value" -o tsv)

az containerapp env storage set \
  --name $ENV_NAME \
  --resource-group $RESOURCE_GROUP \
  --storage-name rakez-storage \
  --azure-file-account-name $STORAGE_ACCOUNT \
  --azure-file-account-key $STORAGE_KEY \
  --azure-file-share-name $SHARE_NAME \
  --access-mode ReadWrite
```

### 1.2 Build and push the image

> **Important:** Always use `az acr build` — do **not** use `docker push`. ACR builds natively on `linux/amd64`; a local Apple Silicon build will fail with a platform mismatch error.

```bash
cd /path/to/openWebUI-YantrikSoft

az acr build \
  --registry $ACR_NAME \
  --image rakez-ai:latest \
  --file Dockerfile.azure \
  --build-arg USE_SLIM=true \
  --platform linux/amd64 \
  .
```

Build takes ~10–15 minutes. You can follow progress in the terminal output.

### 1.3 Deploy the Container App

```bash
ACR_SERVER="$ACR_NAME.azurecr.io"
ACR_PASSWORD=$(az acr credential show --name $ACR_NAME --query "passwords[0].value" -o tsv)

az containerapp create \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --environment $ENV_NAME \
  --image $ACR_SERVER/rakez-ai:latest \
  --registry-server $ACR_SERVER \
  --registry-username $ACR_NAME \
  --registry-password $ACR_PASSWORD \
  --target-port 8080 \
  --ingress external \
  --min-replicas 1 \
  --max-replicas 2 \
  --cpu 2.0 \
  --memory 4.0Gi \
  --env-vars \
      WEBUI_NAME="RAKEZ AI" \
      WEBUI_SECRET_KEY="<generate-a-strong-secret>" \
      DEFAULT_MODELS="gpt-4o" \
      ENABLE_SIGNUP=true \
      OPENAI_API_KEY="<your-openai-key>"
```

### 1.4 Mount persistent storage volume

Write the volume YAML to a file and apply it:

```bash
CONTAINER_IMAGE=$(az containerapp show \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --query "properties.template.containers[0].image" -o tsv)

CONTAINER_NAME=$(az containerapp show \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --query "properties.template.containers[0].name" -o tsv)

cat > /tmp/rakez-volumes.yaml <<EOF
properties:
  template:
    volumes:
    - name: rakez-data-vol
      storageType: AzureFile
      storageName: rakez-storage
    containers:
    - name: $CONTAINER_NAME
      image: $CONTAINER_IMAGE
      volumeMounts:
      - volumeName: rakez-data-vol
        mountPath: /app/backend/data
EOF

az containerapp update \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --yaml /tmp/rakez-volumes.yaml
```

### 1.5 Set WEBUI_URL after first deploy

```bash
APP_URL=$(az containerapp show \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --query "properties.configuration.ingress.fqdn" -o tsv)

az containerapp update \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --set-env-vars WEBUI_URL="https://$APP_URL"
```

---

## 2. New Deploy — Local Docker

### 2.1 Prerequisites
- Docker Desktop running with at least **8 GB RAM** allocated (Preferences → Resources)
- Node.js 22 installed (`nvm use 22`)

### 2.2 Build and run with Docker Compose

```bash
cd /path/to/openWebUI-YantrikSoft

# Build and start (first run downloads Ollama and builds the image — ~10 min)
docker compose -f docker-compose.rakez.yaml up --build -d

# Follow logs
docker compose -f docker-compose.rakez.yaml logs -f rakez-ai
```

The app is available at **http://localhost:3000** once the health check passes.

### 2.3 Environment variables

Edit `docker-compose.rakez.yaml` before running to set:

| Variable | Default | Description |
|----------|---------|-------------|
| `WEBUI_SECRET_KEY` | `change-me-before-production` | **Change this** — used to sign sessions |
| `WEBUI_NAME` | `RAKEZ AI` | App display name |
| `OPENAI_API_KEY` | _(empty)_ | OpenAI key if using cloud models |
| `DEFAULT_MODELS` | `llama3.2` | Default model shown on new chats |

### 2.4 First-time setup

1. Open http://localhost:3000
2. Create the admin account (first signup is always admin)
3. Go to **Admin → Settings → Connections** to configure model providers

### 2.5 Persistent data

Data is stored in the Docker volume `rakez-data` at `/app/backend/data` inside the container. It persists across container restarts. To back it up:

```bash
docker run --rm \
  -v rakez-data:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/rakez-data-backup.tar.gz -C /data .
```

---

## 3. Upgrade — Azure Container Apps

### 3.1 Pull latest source changes

```bash
cd /path/to/openWebUI-YantrikSoft
git pull origin main
```

If there are merge conflicts in RAKEZ-customized files, resolve them before proceeding. Key customized files:
- `backend/open_webui/env.py`
- `src/app.html`
- `src/lib/constants.ts`
- `static/static/custom.css`
- `src/lib/components/app/AppSidebar.svelte`
- `src/lib/components/layout/Sidebar.svelte`

### 3.2 Rebuild and push

```bash
ACR_NAME="rakezdocker"   # your ACR name

az acr build \
  --registry $ACR_NAME \
  --image rakez-ai:latest \
  --file Dockerfile.azure \
  --build-arg USE_SLIM=true \
  --platform linux/amd64 \
  .
```

### 3.3 Deploy the new image

```bash
APP_NAME="rakez-ai"
RESOURCE_GROUP="rakez-rg"

az containerapp update \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --image $ACR_NAME.azurecr.io/rakez-ai:latest
```

Azure Container Apps performs a rolling update — zero downtime. The update typically completes in 2–3 minutes.

### 3.4 Verify the upgrade

```bash
# Check revision status
az containerapp revision list \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --query "[].{name:name,active:properties.active,replicas:properties.replicas,created:properties.createdTime}" \
  -o table

# Check app health
APP_URL=$(az containerapp show \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  --query "properties.configuration.ingress.fqdn" -o tsv)

curl -s "https://$APP_URL/health" | python3 -m json.tool
```

### 3.5 Rollback if needed

```bash
# List recent revisions
az containerapp revision list \
  --name $APP_NAME \
  --resource-group $RESOURCE_GROUP \
  -o table

# Activate the previous revision
az containerapp revision activate \
  --revision <previous-revision-name> \
  --resource-group $RESOURCE_GROUP
```

---

## 4. Upgrade — Local Docker

### 4.1 Pull latest source

```bash
cd /path/to/openWebUI-YantrikSoft
git pull origin main
```

Resolve any conflicts in the RAKEZ-customized files listed in §3.1.

### 4.2 Rebuild and restart

```bash
# Stop the running stack
docker compose -f docker-compose.rakez.yaml down

# Rebuild the image (--no-cache forces a full rebuild)
docker compose -f docker-compose.rakez.yaml build --no-cache rakez-ai

# Start with new image
docker compose -f docker-compose.rakez.yaml up -d

# Watch startup logs
docker compose -f docker-compose.rakez.yaml logs -f rakez-ai
```

> **Note:** Ollama data and RAKEZ AI data are in named volumes and are **not affected** by rebuilds.

### 4.3 Clean up old images

```bash
docker image prune -f
```

---

## Troubleshooting

| Symptom | Cause | Fix |
|---------|-------|-----|
| Build fails with `SIGABRT` / OOM | Node.js out of memory during Vite build | `NODE_OPTIONS="--max-old-space-size=4096"` is set in `Dockerfile.azure` — ensure it wasn't removed |
| ACR build: `fatal: not a git repository` | No `.git` in uploaded tarball | `Dockerfile.azure` stubs a git repo — use `Dockerfile.azure`, not `Dockerfile` for ACR builds |
| ACR build: `unable to understand line FROM --platform=` | ACR classic builder doesn't support BuildKit syntax | `Dockerfile.azure` has this removed — use it instead of the original `Dockerfile` |
| Azure deploy: platform mismatch `linux/amd64` | Image built on Apple Silicon (arm64) | Always use `az acr build --platform linux/amd64` — never `docker push` |
| Login page shows "Sign in to RAKEZ AI (Open WebUI)" | Old backend image running | Rebuild and redeploy — `env.py` fix must be in the running container |
| Volume mount error: `- does not exist` | Inline YAML heredoc shell issue | Write YAML to `/tmp/rakez-volumes.yaml` file, use `--yaml /tmp/...` |
| `ContainerAppImageRequired` on YAML update | Partial YAML requires image field | Always include the current image in the YAML template |

---

## Version History

### v0.9.1-rakez (2026-04-23)

This is the initial RAKEZ-branded release, forked from Open WebUI v0.9.1.

#### Branding & UI changes
- **App name:** All `"Open WebUI"` references replaced with `"RAKEZ"` across frontend, backend, i18n (61 language files), and API responses
- **Logo:** Replaced all logos, favicons, and splash images with RAKEZ branding (`rakez-center-logo.png`)
  - `favicon.png` (32×32), `favicon-96x96.png`, `favicon.ico`, `apple-touch-icon.png` (180×180)
  - PWA manifest icons: `web-app-manifest-192x192.png`, `web-app-manifest-512x512.png`
  - Splash/loading: `splash.png`, `logo.png`
- **Color scheme:** Full RAKEZ brand colors applied
  - Primary navy `#073e61`, accent teal `#41c0be`
  - Sidebar forced to dark navy in light mode
  - Blue-tinted gray scale replaces Tailwind defaults in light mode
- **Background:** RAKEZ pattern (`right-pattern_800.png`) used on splash screen and main app background (light mode, fixed attachment)
- **Default theme:** Changed from `system` to `light`

#### Backend changes
- `backend/open_webui/env.py`: Removed auto-append of `" (Open WebUI)"` to `WEBUI_NAME`; default changed from `'Open WebUI'` to `'RAKEZ'`
- `backend/open_webui/main.py`: API title changed to `'RAKEZ'`
- `backend/open_webui/routers/openai.py`: `X-Title` header changed to `'RAKEZ'`
- `backend/open_webui/utils/oauth.py`: OAuth client name changed to `'RAKEZ'`
- `backend/open_webui/utils/automations.py`: Default app name fallback changed to `'RAKEZ'`

#### Frontend changes
- `src/app.html`: RAKEZ title, theme-color `#073e61`, RAKEZ splash logo, pattern background
- `src/lib/constants.ts`: `APP_NAME = 'RAKEZ'`
- `static/static/custom.css`: Full RAKEZ brand theme (CSS custom properties, sidebar, buttons, scrollbars, forms)
- `src/lib/components/app/AppSidebar.svelte`: RAKEZ logo, removed invert filter
- `src/lib/components/layout/Sidebar.svelte`: RAKEZ logo, removed invert filter

#### Infrastructure
- `Dockerfile.azure`: New Dockerfile for Azure Container Registry builds
  - Removed BuildKit syntax directive (incompatible with ACR classic builder)
  - Removed `--platform=$BUILDPLATFORM` (incompatible with ACR)
  - Added `git init` stub to satisfy Vite git plugin
  - `NODE_OPTIONS="--max-old-space-size=4096"` to prevent OOM during build
- `docker-compose.rakez.yaml`: New Compose file for local RAKEZ testing with Ollama
- `Dockerfile`: Added `NODE_OPTIONS="--max-old-space-size=4096"` (was commented out)
