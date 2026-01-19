# Domain & DNS Setup Skill

When the user invokes `/domain` or asks about domain configuration, DNS setup, or SSL certificates, follow this workflow using Cloudflare.

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/context.md` - Available domains (careerengine.us, stevesprompt.us, flopost.io, closie.app)
- `/business_os/execution/current_project/project_brief.md` - What we're building
- `/business_os/execution/current_project/deployment_info.md` - Where app is hosted

**Should read if relevant:**
- `/business_os/execution/current_project/tech_stack.md` - Hosting platform

**Should write to:**
- `/business_os/execution/current_project/deployment_info.md` - Update domain config
- `/business_os/meta/system_log.md` - Log DNS changes

**Example:**
When `domain-dns-setup.md` skill runs, it should:
1. Read context.md to see available domains
2. Read deployment_info.md to know where app is hosted
3. Recommend appropriate domain based on audience (Chinese → careerengine.us, creators → flopost.io)
4. Configure DNS in Cloudflare
5. Update deployment_info.md with domain mapping
6. Log changes to system_log.md

---

## Available Domains

| Domain | Purpose | Audience |
|--------|---------|----------|
| `*.careerengine.us` | Main business (10yr website) | Chinese community |
| `*.stevesprompt.us` | Personal apps & projects | General |
| `*.flopost.io` | Content creator tools | Creators/marketers |
| `*.closie.app` | Fashion-related apps | Fashion enthusiasts |

All domains are managed in **Cloudflare**.

---

## Current Domain Usage

### careerengine.us
| Subdomain | Service | Purpose |
|-----------|---------|---------|
| `visa.careerengine.us` | web-visa | Visa services |
| `accounts.careerengine.us` | web-accounts | User authentication |
| `posts.careerengine.us` | web-posts | Posts/content |
| `static.careerengine.us` | static | Static file serving |
| `services.careerengine.us` | services | Backend API |

### flopost.io
| Subdomain | Service | Purpose |
|-----------|---------|---------|
| `flopost.io` | flopost-web | Main web app |
| `services.flopost.io` | flopost-service | Backend API |
| `image-services.flopost.io` | flopost-image-service | Image processing |

### closie.app
| Subdomain | Service | Purpose |
|-----------|---------|---------|
| `closie.app` | closie-web | Main web app |
| `api.closie.app` | closie-services | Backend API |

### stevesprompt.us
| Subdomain | Service | Purpose |
|-----------|---------|---------|
| `stevesprompt.us` | stevesprompt-web | Main web app |

---

## 1. Add New Subdomain (`/domain add`)

### Option A: Via Cloudflare Dashboard (Browser)

**Step 1: Open Cloudflare**
```
Use browser automation to:
1. Navigate to https://dash.cloudflare.com
2. Login (may need credentials)
3. Select the domain (e.g., flopost.io)
4. Go to DNS → Records
5. Click "Add record"
```

**Step 2: Add DNS Record**
```
Type: A (or CNAME)
Name: [subdomain] (e.g., "api" for api.flopost.io)
Content: [CELB2 IP address]  # Point to load balancer
Proxy status: Proxied (orange cloud) ✓
TTL: Auto
```

**Step 3: Verify**
```bash
# Check DNS propagation
dig +short api.flopost.io

# Or use online checker
# https://dnschecker.org
```

### Option B: Via Cloudflare API

```bash
# Using curl
curl -X POST "https://api.cloudflare.com/client/v4/zones/{zone_id}/dns_records" \
  -H "Authorization: Bearer {api_token}" \
  -H "Content-Type: application/json" \
  --data '{
    "type": "A",
    "name": "api",
    "content": "YOUR_LB_IP",
    "ttl": 1,
    "proxied": true
  }'
```

---

## 2. SSL Configuration (`/domain ssl`)

### Cloudflare Handles SSL Automatically

When using Cloudflare proxy (orange cloud):
- **Browser → Cloudflare**: Automatic SSL (Universal SSL)
- **Cloudflare → Origin**: Uses HTTP (port 80) since Nginx listens on 80

### SSL/TLS Mode (Recommended: Full)

```
Cloudflare Dashboard → SSL/TLS → Overview
Select: Full (or Full Strict if origin has valid cert)
```

| Mode | Security | When to Use |
|------|----------|-------------|
| Off | None | Never |
| Flexible | Partial | Not recommended |
| Full | Good | **Default choice** |
| Full (Strict) | Best | If origin has valid SSL cert |

### Edge Certificates (Free)
- Automatically provisioned by Cloudflare
- Covers `domain.com` and `*.domain.com`
- Auto-renews

---

## 3. Add New Domain for New Project (`/domain new-project`)

### Workflow for New Subdomain

**Step 1: Choose Domain Based on Project**
```
Content/Creator tool → flopost.io
Fashion related     → closie.app
Personal/General    → stevesprompt.us
Chinese community   → careerengine.us
```

**Step 2: Add DNS Record in Cloudflare**
- Type: A record
- Point to CELB2 (load balancer)
- Enable proxy (orange cloud)

**Step 3: Add Nginx Config**
```bash
# Create config file
touch /Users/yellowsunhy/Desktop/projects/ce-projects/ce-core/do-provision/nginx-configs/[project].conf
```

```nginx
upstream my_project {
    least_conn;
    server ceappnode1:[PORT];
    server ceappnode2:[PORT];
}

server {
    listen      80;
    server_name myproject.flopost.io;
    access_log /var/log/nginx/my-project-access.log;
    error_log  /var/log/nginx/my-project-error.log error;

    location / {
        gzip on;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Host $http_host;
        proxy_set_header X-NginX-Proxy true;

        proxy_pass http://my_project;
        proxy_redirect off;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

**Step 4: Deploy Nginx Config**
```bash
cd /Users/yellowsunhy/Desktop/projects/ce-projects/ce-core/do-provision
sh masterScript.sh CELB2 update-nginx [project]
```

**Step 5: Verify**
```bash
# Test domain
curl -I https://myproject.flopost.io
```

---

## 4. Cloudflare Settings (`/domain cloudflare`)

### Recommended Settings per Domain

**SSL/TLS:**
- Mode: Full
- Always Use HTTPS: On
- Minimum TLS Version: TLS 1.2

**Speed:**
- Auto Minify: HTML, CSS, JS
- Brotli: On

**Caching:**
- Caching Level: Standard
- Browser Cache TTL: 4 hours (or respect origin)

**Security:**
- Security Level: Medium
- Bot Fight Mode: On
- Challenge Passage: 30 minutes

### Page Rules (Optional)

**Force HTTPS:**
```
URL: *flopost.io/*
Setting: Always Use HTTPS
```

**Cache Static Assets:**
```
URL: *flopost.io/static/*
Setting: Cache Level → Cache Everything
Edge Cache TTL: 1 month
```

---

## 5. Email Configuration (`/domain email`)

### Using External Email Services

For business emails, configure MX records:

**Google Workspace:**
```
Type: MX
Name: @
Priority: 1
Content: ASPMX.L.GOOGLE.COM
(Add all 5 Google MX records)
```

**SPF Record:**
```
Type: TXT
Name: @
Content: v=spf1 include:_spf.google.com ~all
```

**DKIM Record:**
```
Type: TXT
Name: google._domainkey
Content: [Provided by Google Workspace]
```

---

## 6. Troubleshooting (`/domain troubleshoot`)

### Common Issues

**Site Not Loading:**
```bash
# Check DNS resolution
dig +short mysite.flopost.io

# Check if Cloudflare is proxying
dig mysite.flopost.io  # Look for Cloudflare IPs

# Check nginx is receiving traffic
ssh root@CELB2 'tail -f /var/log/nginx/mysite-access.log'
```

**SSL Errors:**
```
1. Verify Cloudflare proxy is enabled (orange cloud)
2. Check SSL/TLS mode is "Full" not "Flexible"
3. Verify origin server is accessible on port 80
```

**502 Bad Gateway:**
```bash
# Check if upstream servers are healthy
ssh root@CEAppNode1 'docker ps | grep myservice'

# Check nginx upstream config
ssh root@CELB2 'cat /etc/nginx/conf.d/mysite.conf'

# Check nginx error logs
ssh root@CELB2 'tail -f /var/log/nginx/mysite-error.log'
```

**DNS Not Propagating:**
```bash
# Check different DNS servers
dig @8.8.8.8 mysite.flopost.io
dig @1.1.1.1 mysite.flopost.io

# Check Cloudflare status
# https://www.cloudflarestatus.com
```

---

## 7. DNS Records Reference

### Current Infrastructure

| Record | Type | Points To |
|--------|------|-----------|
| `flopost.io` | A | CELB2 IP |
| `*.flopost.io` | A | CELB2 IP |
| `closie.app` | A | CELB2 IP |
| `*.closie.app` | A | CELB2 IP |

### Adding New Subdomains

Always point to **CELB2** (load balancer), not directly to app nodes.

```
Cloudflare DNS → CELB2 (Nginx) → CEAppNode1/CEAppNode2
```

---

## 8. Browser Automation for Cloudflare

When configuring DNS via browser:

```
1. Navigate to https://dash.cloudflare.com
2. Login with credentials (may need user to input)
3. Select domain from list
4. Go to DNS → Records
5. Add/Edit records as needed
6. Verify changes took effect
```

### Common Cloudflare Locations
- DNS Records: Domain → DNS → Records
- SSL Settings: Domain → SSL/TLS → Overview
- Page Rules: Domain → Rules → Page Rules
- Analytics: Domain → Analytics

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/domain add [subdomain]` | Add new subdomain |
| `/domain ssl` | Configure SSL settings |
| `/domain new-project [name]` | Full setup for new project |
| `/domain cloudflare` | Review Cloudflare settings |
| `/domain email` | Configure email records |
| `/domain troubleshoot` | Debug DNS/SSL issues |

---

## Domain Selection Guide

| Project Type | Recommended Domain |
|--------------|-------------------|
| B2B services, business apps | careerengine.us |
| Content tools, creator economy | flopost.io |
| Fashion, style, clothing | closie.app |
| Developer tools, utilities | stevesprompt.us |

### Domain Positioning
- **careerengine.us** - "Everything domain" - general business, B2B services, professional apps
- **stevesprompt.us** - Developer tooling, utilities, personal tools
- **flopost.io** - Content creation, social media, creator economy
- **closie.app** - Fashion and style related
