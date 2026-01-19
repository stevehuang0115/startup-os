# Web App Deployment Skill

When deploying web applications, follow this Docker-based workflow for the CE/Digital Ocean infrastructure.

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/context.md` - Steve's tech stack, infrastructure preferences
- `/business_os/execution/current_project/project_brief.md` - What we're building
- `/business_os/execution/current_project/deployment_info.md` - Where things live

**Should write to:**
- `/business_os/execution/current_project/deployment_info.md` - Update after deploying
- `/business_os/meta/system_log.md` - Log deployment activities

---

## Infrastructure Overview

```
┌─────────────────────────────────────────────────────────────┐
│                        Cloudflare                           │
│            (DNS, SSL, CDN for all domains)                  │
└─────────────────────────┬───────────────────────────────────┘
                          │
                          ▼
┌─────────────────────────────────────────────────────────────┐
│                    CELB2 (Nginx LB)                         │
│                  Load Balancer Server                       │
└───────────────┬─────────────────────────┬───────────────────┘
                │                         │
                ▼                         ▼
┌───────────────────────┐   ┌───────────────────────┐
│     CEAppNode1        │   │     CEAppNode2        │
│  (Docker Containers)  │   │  (Docker Containers)  │
└───────────────────────┘   └───────────────────────┘
```

### Servers
| Server | Role | Purpose |
|--------|------|---------|
| CEAppNode1 | App Server 1 | Docker Compose host |
| CEAppNode2 | App Server 2 | Docker Compose host |
| CELB2 | Load Balancer | Nginx reverse proxy |

### Private Docker Registry
- **Registry:** `dr.careerengine.dev`
- All images are pushed here before deployment

---

## Key Paths

```
/Users/yellowsunhy/Desktop/projects/ce-projects/ce-core/do-provision/
├── masterScript.sh              # Main deployment script
├── app-node-templates/
│   └── docker-compose.yml       # Docker Compose config for all services
├── app-node-envs/
│   └── *.env                    # Environment variables per service
└── nginx-configs/
    └── *.conf                   # Nginx configs per service/domain
```

### Example Projects (Reference for Docker patterns)
- `/Users/yellowsunhy/Desktop/projects/flopost/` - Monorepo with docker-build.js
- `/Users/yellowsunhy/Desktop/projects/stevesprompt/` - Monorepo with docker-build.js

---

## Docker Build Script Pattern

Each project uses a `docker-build.js` script in the `/scripts/` directory.

### How It Works

1. **Reads package.json** from the target service:
   - `name` → Docker image name (e.g., `flopost-service`)
   - `version` → Docker image tag (e.g., `2.1.7`)

2. **Builds with docker buildx** for multi-platform support:
   - `linux/amd64` (Intel/AMD servers)
   - `linux/arm64` (ARM servers)

3. **Pushes to registry** `dr.careerengine.dev/`

### Usage

```bash
# From the service directory
npm run deploy:prod              # Build for both platforms
npm run deploy:prod amd64        # Build for amd64 only (faster)

# Or directly call the script
node scripts/docker-build.js service amd64
node scripts/docker-build.js apps/web amd64
```

### Example package.json Scripts

```json
{
  "name": "flopost-service",
  "version": "2.1.7",
  "scripts": {
    "deploy:prod": "node ../scripts/docker-build.js service amd64"
  }
}
```

```json
{
  "name": "stevesprompt-web",
  "version": "1.0.9",
  "scripts": {
    "deploy:prod": "node ../../scripts/docker-build.js apps/web"
  }
}
```

### docker-build.js Location

| Project | Script Location |
|---------|-----------------|
| flopost | `/Users/yellowsunhy/Desktop/projects/flopost/scripts/docker-build.js` |
| stevesprompt | `/Users/yellowsunhy/Desktop/projects/stevesprompt/scripts/docker-build.js` |

---

## Complete Deployment Process

### Step 1: Update Version in package.json

Bump the version number:
```json
{
  "name": "my-service",
  "version": "1.0.1"  // Increment this
}
```

### Step 2: Build and Push Docker Image

```bash
# From the service directory
npm run deploy:prod amd64

# This runs: docker buildx build --platform linux/amd64 --push \
#   -t dr.careerengine.dev/my-service:1.0.1 .
```

### Step 3: Update docker-compose.yml

Edit `/do-provision/app-node-templates/docker-compose.yml`:
```yaml
my-service:
    image: 'dr.careerengine.dev/my-service:1.0.1'  # Update version
    restart: always
    ports:
        - '9999:3000'
    logging: *default-logging
```

### Step 4: Deploy to App Nodes

```bash
cd /Users/yellowsunhy/Desktop/projects/ce-projects/ce-core/do-provision

# Deploy to both nodes
sh masterScript.sh CEAppNode1 restart my-service
sh masterScript.sh CEAppNode2 restart my-service
```

### Step 5: Update Nginx (if new service)

```bash
# Create nginx config first in /do-provision/nginx-configs/my-service.conf
sh masterScript.sh CELB2 update-nginx my-service
```

### Step 6: Add DNS in Cloudflare (if new domain)

1. Go to Cloudflare dashboard
2. Select domain (stevesprompt.us, flopost.io, etc.)
3. Add A record pointing to CELB2 IP with proxy enabled

---

## Quick Reference Commands

### Build and Push Image
```bash
cd /path/to/service
npm run deploy:prod amd64
```

### Deploy Service
```bash
cd /Users/yellowsunhy/Desktop/projects/ce-projects/ce-core/do-provision
sh masterScript.sh CEAppNode1 restart [service-name]
sh masterScript.sh CEAppNode2 restart [service-name]
```

### Update Nginx
```bash
sh masterScript.sh CELB2 update-nginx [config-name]
```

### View Logs
```bash
sh masterScript.sh CEAppNode1 logs [service-name]
```

---

## Current Services (docker-compose.yml)

| Service | Port | Domain | Image |
|---------|------|--------|-------|
| flopost-web | 8001 | flopost.io | dr.careerengine.dev/flopost-web |
| flopost-service | 8081 | services.flopost.io | dr.careerengine.dev/flopost-service |
| stevesprompt-web | 10008 | stevesprompt.us | dr.careerengine.dev/stevesprompt-web |
| enrichapi-web | 10009 | enrich.careerengine.us | dr.careerengine.dev/enrichapi-web |

---

## Dockerfile Patterns

### Node.js Backend Service (Express/Fastify)

```dockerfile
# Build stage
FROM node:18-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:18-alpine
WORKDIR /app
COPY --from=build /app/dist ./dist
COPY --from=build /app/package*.json ./
RUN npm ci --only=production
EXPOSE 3000
CMD ["node", "dist/app.js"]
```

### Next.js Web App

```dockerfile
FROM node:20-alpine AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app
COPY package*.json ./
RUN npm ci

FROM node:20-alpine AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .
ENV NEXT_TELEMETRY_DISABLED=1
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production
RUN addgroup --system nodejs && adduser --system nextjs
COPY --from=builder --chown=nextjs:nodejs /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static
USER nextjs
EXPOSE 3000
CMD ["node", "server.js"]
```

### Static HTML (Simple Nginx)

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

---

## Creating a New Project with Docker Build

### Option 1: Simple Static Site

Create these files:
1. `Dockerfile` - nginx:alpine serving static files
2. `package.json` - with name and version
3. `index.html` - your content

Then manually build:
```bash
docker build -t dr.careerengine.dev/my-site:1.0.0 .
docker push dr.careerengine.dev/my-site:1.0.0
```

### Option 2: Full Project with docker-build.js

1. Create project structure with `package.json`
2. Copy `docker-build.js` from flopost or stevesprompt
3. Add `deploy:prod` script to package.json
4. Run `npm run deploy:prod`

---

## Troubleshooting

### Container not starting
```bash
sh masterScript.sh CEAppNode1 logs [service-name]
```

### 502 Bad Gateway
1. Check container is running: `docker ps | grep [service]`
2. Check nginx config has correct port
3. Check nginx error logs

### Image not found
1. Verify image was pushed: `docker pull dr.careerengine.dev/[image]:[tag]`
2. Check docker-compose.yml has correct image name and tag

### Build fails with network timeout
```bash
# Try single platform build
npm run deploy:prod amd64
```
