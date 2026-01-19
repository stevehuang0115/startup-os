# Database Setup Skill

When the user invokes `/database` or `/db` or asks about database configuration, follow the appropriate workflow based on the chosen provider.

---

## Required Context Files

**Must read before execution:**
- `/business_os/config/context.md` - Preferred databases (Supabase, PlanetScale)
- `/business_os/config/constraints.md` - Budget limits
- `/business_os/execution/current_project/project_brief.md` - What we're building
- `/business_os/execution/current_project/tech_stack.md` - Current tech decisions

**Should read if relevant:**
- `/business_os/execution/current_project/deployment_info.md` - Where app is deployed

**Should write to:**
- `/business_os/execution/current_project/tech_stack.md` - Update database section
- `/business_os/execution/current_project/deployment_info.md` - Add connection strings (not secrets)
- `/business_os/meta/system_log.md` - Log database setup

**Example:**
When `database-setup.md` skill runs, it should:
1. Read context.md for database preferences (Supabase preferred)
2. Read constraints.md to stay within budget (free tier preferred)
3. Read project requirements from project_brief.md
4. Set up database on appropriate provider
5. Update tech_stack.md with database choice
6. Update deployment_info.md with connection info (not credentials)

---

## Database Selection Guide

| Provider | Best For | Free Tier | Scaling |
|----------|----------|-----------|---------|
| **Supabase** | Postgres + Auth + Realtime | 500MB, 2 projects | Auto |
| **PlanetScale** | MySQL, branching workflow | 5GB, 1B row reads/mo | Horizontal |
| **Neon** | Serverless Postgres | 3GB, branching | Auto |
| **Railway** | Postgres/MySQL/Redis | $5 credit | Manual |
| **Turso** | SQLite edge, low latency | 9GB, 500 locations | Edge |
| **MongoDB Atlas** | Document DB, flexible schema | 512MB | Auto |

---

## 1. Supabase Setup (`/db supabase`)

### Initial Setup

**Step 1: Create Project**
1. Go to [supabase.com](https://supabase.com)
2. Create new project
3. Save the generated password securely
4. Wait for project to initialize (~2 minutes)

**Step 2: Get Connection Strings**
```
Project Settings → Database → Connection string

# Direct connection (for migrations)
postgresql://postgres:[PASSWORD]@db.[PROJECT-REF].supabase.co:5432/postgres

# Pooled connection (for app - recommended)
postgresql://postgres.[PROJECT-REF]:[PASSWORD]@aws-0-[REGION].pooler.supabase.com:6543/postgres?pgbouncer=true
```

**Step 3: Install Client**
```bash
npm install @supabase/supabase-js
```

**Step 4: Initialize Client**
```typescript
import { createClient } from '@supabase/supabase-js'

const supabase = createClient(
  process.env.SUPABASE_URL!,
  process.env.SUPABASE_ANON_KEY!
)
```

### Environment Variables
```env
SUPABASE_URL=https://[PROJECT-REF].supabase.co
SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
SUPABASE_SERVICE_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9... # Server-side only
DATABASE_URL=postgresql://postgres:[PASSWORD]@db.[PROJECT-REF].supabase.co:5432/postgres
```

### Create Tables (SQL Editor or Migrations)
```sql
-- Users table (extends Supabase auth)
CREATE TABLE profiles (
  id UUID REFERENCES auth.users PRIMARY KEY,
  username TEXT UNIQUE,
  full_name TEXT,
  avatar_url TEXT,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Enable Row Level Security
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;

-- Policy: Users can read all profiles
CREATE POLICY "Profiles are viewable by everyone"
  ON profiles FOR SELECT
  USING (true);

-- Policy: Users can update own profile
CREATE POLICY "Users can update own profile"
  ON profiles FOR UPDATE
  USING (auth.uid() = id);
```

### Common Queries
```typescript
// Insert
const { data, error } = await supabase
  .from('profiles')
  .insert({ username: 'john', full_name: 'John Doe' })

// Select
const { data, error } = await supabase
  .from('profiles')
  .select('*')
  .eq('username', 'john')
  .single()

// Update
const { data, error } = await supabase
  .from('profiles')
  .update({ full_name: 'John Smith' })
  .eq('id', userId)

// Delete
const { error } = await supabase
  .from('profiles')
  .delete()
  .eq('id', userId)

// Realtime subscription
const subscription = supabase
  .channel('profiles')
  .on('postgres_changes',
    { event: '*', schema: 'public', table: 'profiles' },
    (payload) => console.log(payload)
  )
  .subscribe()
```

---

## 2. PlanetScale Setup (`/db planetscale`)

### Initial Setup

**Step 1: Create Database**
1. Go to [planetscale.com](https://planetscale.com)
2. Create new database
3. Select region closest to your app

**Step 2: Get Connection String**
```
Database → Connect → Create password
Select your framework (e.g., Prisma, Node.js)
Copy connection string
```

**Step 3: Install CLI (Optional)**
```bash
# macOS
brew install planetscale/tap/pscale

# Login
pscale auth login
```

### Environment Variables
```env
DATABASE_URL='mysql://[USER]:[PASSWORD]@[HOST]/[DATABASE]?ssl={"rejectUnauthorized":true}'
```

### With Prisma
```prisma
// schema.prisma
datasource db {
  provider     = "mysql"
  url          = env("DATABASE_URL")
  relationMode = "prisma" // Required for PlanetScale
}

generator client {
  provider = "prisma-client-js"
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  createdAt DateTime @default(now())
}
```

```bash
# Generate client
npx prisma generate

# Push schema (development)
npx prisma db push

# Create deploy request (production)
pscale deploy-request create my-db main --from dev
```

### Branching Workflow
```bash
# Create development branch
pscale branch create my-db dev

# Connect to branch
pscale connect my-db dev --port 3309

# Make schema changes on dev branch
# Then create deploy request to merge to main
pscale deploy-request create my-db main --from dev
```

---

## 3. Neon Setup (`/db neon`)

### Initial Setup

**Step 1: Create Project**
1. Go to [neon.tech](https://neon.tech)
2. Create new project
3. Copy connection string

**Step 2: Connection String**
```env
DATABASE_URL=postgresql://[USER]:[PASSWORD]@[HOST]/[DATABASE]?sslmode=require
```

### With Drizzle ORM
```typescript
// db/schema.ts
import { pgTable, serial, text, timestamp } from 'drizzle-orm/pg-core'

export const users = pgTable('users', {
  id: serial('id').primaryKey(),
  email: text('email').notNull().unique(),
  name: text('name'),
  createdAt: timestamp('created_at').defaultNow()
})
```

```typescript
// db/index.ts
import { drizzle } from 'drizzle-orm/neon-http'
import { neon } from '@neondatabase/serverless'

const sql = neon(process.env.DATABASE_URL!)
export const db = drizzle(sql)
```

### Branching (Preview Environments)
```bash
# Create branch for PR
neonctl branches create --name pr-123

# Get connection string for branch
neonctl connection-string pr-123
```

---

## 4. Railway Database (`/db railway`)

### Add Database to Project
```bash
# Add PostgreSQL
railway add --database postgres

# Add MySQL
railway add --database mysql

# Add Redis
railway add --database redis

# Add MongoDB
railway add --database mongo
```

### Get Connection URL
```bash
railway variables
# Copy DATABASE_URL or REDIS_URL
```

### Connect Locally
```bash
# Proxy to database
railway connect postgres

# Or use connection string in .env
railway variables > .env
```

---

## 5. Quick Setup Checklist

```markdown
## Database Setup Checklist

- [ ] Provider selected based on requirements
- [ ] Project/database created
- [ ] Connection string obtained
- [ ] Connection string added to environment variables
- [ ] ORM/client installed and configured
- [ ] Schema defined
- [ ] Migrations created (if applicable)
- [ ] Row Level Security enabled (if using Supabase)
- [ ] Connection pooling configured for serverless
- [ ] Backup strategy defined
```

---

## 6. Connection Pooling (Important for Serverless)

### Why It Matters
Serverless functions create new connections per invocation. Without pooling, you'll exhaust database connections.

### Solutions

**Supabase:** Use pooled connection string (port 6543)

**PlanetScale:** Built-in, no action needed

**Neon:** Use `@neondatabase/serverless` driver

**Self-hosted Postgres:** Use PgBouncer
```bash
# Install PgBouncer
sudo apt install pgbouncer

# Configure /etc/pgbouncer/pgbouncer.ini
[databases]
mydb = host=localhost dbname=mydb

[pgbouncer]
pool_mode = transaction
max_client_conn = 1000
default_pool_size = 20
```

---

## Quick Commands

| Command | Action |
|---------|--------|
| `/db supabase` | Setup Supabase database |
| `/db planetscale` | Setup PlanetScale database |
| `/db neon` | Setup Neon database |
| `/db railway` | Add Railway database |
| `/db migrate` | Run database migrations |
| `/db schema` | Generate schema from models |
| `/db seed` | Seed database with test data |
