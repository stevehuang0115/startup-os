# Deployment Info

**Project:** EnrichAPI - Data Enrichment Landing Page
**Last Updated:** 2026-01-14
**Status:** ✅ LIVE at https://enrich.careerengine.us

---

## Domain Decision

**Selected:** `enrich.careerengine.us`

**Rationale:**
- stevesprompt.us is for personal projects/experiments (per domain guide)
- "enrich" clearly describes the product (data enrichment)
- Neutral domain for B2B SaaS validation

---

## Landing Page Files

**Source Location:** `/business_os/execution/current_project/landing-page/`

| File | Description |
|------|-------------|
| `index.html` | Single-page landing page with Tailwind CSS CDN |

**Features:**
- Email capture form (Formspree integration - no backend needed)
- Pricing section ($49/$99/$199 tiers)
- Problem/solution messaging targeting SMBs
- Mobile responsive

---

## Docker Deployment (Proper Approach)

### Step 1: Create Dockerfile

Create `/business_os/execution/current_project/landing-page/Dockerfile`:

```dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

### Step 2: Build Docker Image

```bash
cd /Users/yellowsunhy/Desktop/projects/justslash/business_os/execution/current_project/landing-page
docker build -t dr.careerengine.dev/enrichapi-web:1.0.0 .
```

### Step 3: Push to Registry

```bash
docker push dr.careerengine.dev/enrichapi-web:1.0.0
```

### Step 4: Add to docker-compose.yml

Edit `/do-provision/app-node-templates/docker-compose.yml`:

```yaml
enrichapi-web:
    image: 'dr.careerengine.dev/enrichapi-web:1.0.0'
    restart: always
    ports:
        - '10009:80'
    logging: *default-logging
```

### Step 5: Deploy to App Nodes

```bash
cd /Users/yellowsunhy/Desktop/projects/ce-projects/ce-core/do-provision
sh masterScript.sh CEAppNode1 restart enrichapi-web
sh masterScript.sh CEAppNode2 restart enrichapi-web
```

### Step 6: Create Nginx Config

File: `/do-provision/nginx-configs/enrichapi.conf`

```nginx
upstream enrichapi_web {
    least_conn;
    server ceappnode1:10009;
    server ceappnode2:10009;
}

server {
    listen      80;
    server_name enrich.careerengine.us;
    access_log /var/log/nginx/enrichapi-access.log;
    error_log  /var/log/nginx/enrichapi-error.log error;

    location / {
        gzip on;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_set_header X-NginX-Proxy true;

        proxy_pass http://enrichapi_web;
        proxy_redirect off;
    }
}
```

### Step 7: Deploy Nginx Config

```bash
sh masterScript.sh CELB2 update-nginx enrichapi
```

### Step 8: Add DNS in Cloudflare

- Domain: `stevesprompt.us`
- Type: A
- Name: `enrich`
- Content: CELB2 IP
- Proxy: Proxied (orange cloud)

---

## Email Capture

**Provider:** Formspree (free tier)
**Endpoint:** `https://formspree.io/f/xwpkqvgn`
**Limit:** 50 submissions/month (sufficient for validation)

---

## Deployment Checklist

### Pre-Deployment
- [x] Landing page HTML created
- [x] Formspree email capture integrated
- [x] Dockerfile created
- [x] Docker image built (linux/amd64)
- [x] Image pushed to dr.careerengine.dev
- [x] docker-compose.yml updated

### Deployment
- [x] Deploy to CEAppNode1
- [x] Deploy to CEAppNode2
- [x] Nginx config created
- [x] Nginx deployed to CELB2
- [x] DNS record added in Cloudflare (careerengine.us)

### Post-Deployment
- [x] HTTPS verified (Cloudflare)
- [ ] Form submission tested
- [ ] Analytics working

---

## Port Allocation

| Service | Port | Notes |
|---------|------|-------|
| enrichapi-web | 10009 | Available (after stevesprompt-web on 10008) |

---

## Deployment History

| Date | Version | Notes | Status |
|------|---------|-------|--------|
| 2026-01-14 | v0.1 | Landing page HTML created | Done |
| 2026-01-14 | v0.2 | Formspree integration | Done |
| 2026-01-14 | v0.3 | Updated to Docker deployment model | Done |
| 2026-01-14 | v1.0.0 | Initial deploy - Docker build (amd64), pushed to registry, deployed to both app nodes | Done |
| 2026-01-14 | v1.0.1 | Rewrote page: founder story, testimonials, comparison table, FAQ | Done |
| 2026-01-14 | v1.0.2 | Self-critique improvements: urgency counter, trust badges | Done |
| 2026-01-14 | v1.0.3 | Competitive research updates: Apollo LinkedIn blacklist messaging, r/sales quotes, "No LinkedIn scraping" badge | ✅ LIVE |
