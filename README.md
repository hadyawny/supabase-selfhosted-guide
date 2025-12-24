# Self-Hosted Supabase, Edge Functions & MinIO Guide

Complete step-by-step documentation for deploying and managing self-hosted Supabase with edge functions and MinIO storage.

This guide covers everything you need to set up a production-ready self-hosted Supabase instance with S3-compatible object storage (MinIO) and serverless edge functions.

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Environment Configuration](#environment-configuration)
4. [MinIO Storage Setup](#minio-storage-setup)
5. [Edge Functions](#edge-functions)
6. [Deployment](#deployment)
7. [Troubleshooting](#troubleshooting)
8. [Maintenance Scripts](#maintenance-scripts)

---

## Overview

This guide covers self-hosted Supabase deployment with:
- PostgreSQL database
- Supabase Auth, Storage, and Realtime
- MinIO for S3-compatible object storage (with optional GCS sync)
- Edge Functions (Deno runtime)
- Docker Compose for orchestration

### Key Services

| Service | Port | Purpose |
|---------|------|---------|
| Supabase Studio | 3000 | Admin dashboard |
| Supabase Kong API | 8000 | API Gateway |
| PostgreSQL | 5433 | Database (changed from 5432 to avoid conflicts) |
| MinIO | 9000 | S3-compatible storage |
| MinIO Console | 9001 | MinIO admin UI |
| Edge Functions | Internal | Serverless functions |

---

## Architecture

```
                    ┌─────────────────────┐
                    │   Client App        │
                    └──────────┬──────────┘
                               │
                               ▼
┌────────────────────────────────────────────────────────────┐
│           Supabase Kong API Gateway (Port 8000)            │
│     Routes: /auth, /rest, /storage, /functions, /realtime │
└──────┬──────────┬──────────┬──────────┬──────────┬────────┘
       │          │          │          │          │
       ▼          ▼          ▼          ▼          ▼
   ┌──────┐  ┌──────┐  ┌─────────┐  ┌─────────┐  ┌─────────┐
   │ Auth │  │ REST │  │ Storage │  │Functions│  │Realtime │
   └──┬───┘  └──┬───┘  └────┬────┘  └────┬────┘  └────┬────┘
      │         │           │            │            │
      │         │           ▼            │            │
      │         │      ┌─────────┐       │            │
      │         │      │  MinIO  │       │            │
      │         │      │ (9000)  │       │            │
      │         │      └────┬────┘       │            │
      │         │           │            │            │
      │         │           │ Syncs to   │            │
      │         │           ▼            │            │
      │         │      ┌─────────┐       │            │
      │         │      │   GCS   │       │            │
      │         │      └─────────┘       │            │
      │         │                        │            │
      └─────────┴────────────────────────┴────────────┘
                         │
                         ▼
              ┌──────────────────────┐
              │  PostgreSQL (5433)   │
              └──────────────────────┘
```

---

## Environment Configuration

### Primary Environment File
**Location:** `.env` file in your Supabase Docker directory

This file contains all Supabase service configurations. Key sections:

#### 1. Security Secrets (MUST CHANGE IN PRODUCTION)

```bash
POSTGRES_PASSWORD=<YOUR_SECURE_POSTGRES_PASSWORD>
JWT_SECRET=<YOUR_JWT_SECRET_BASE64>
ANON_KEY=<YOUR_ANON_JWT_KEY>
SERVICE_ROLE_KEY=<YOUR_SERVICE_ROLE_JWT_KEY>
DASHBOARD_USERNAME=<YOUR_DASHBOARD_USERNAME>
DASHBOARD_PASSWORD=<YOUR_DASHBOARD_PASSWORD>
```

**How to generate these values:**
- `POSTGRES_PASSWORD`: Any strong password
- `JWT_SECRET`: Run `openssl rand -base64 32`
- `ANON_KEY` and `SERVICE_ROLE_KEY`: Generate JWT tokens with the JWT_SECRET
- Dashboard credentials: Choose secure username and password

#### 2. Database Configuration

```bash
POSTGRES_HOST=db
POSTGRES_DB=postgres
POSTGRES_PORT=5433  # Changed from 5432 to avoid conflicts
```

#### 3. Auth Configuration

```bash
SITE_URL=<YOUR_SITE_URL>  # e.g., http://localhost:3080 or https://yourdomain.com
API_EXTERNAL_URL=<YOUR_API_URL>  # e.g., http://localhost:8080 or https://api.yourdomain.com
JWT_EXPIRY=3600
DISABLE_SIGNUP=false  # Set to true after initial setup
```

#### 4. Email Configuration (Optional - Resend)

```bash
SMTP_HOST=smtp.resend.com
SMTP_PORT=465
SMTP_USER=resend
SMTP_PASS=<YOUR_RESEND_API_KEY>
SMTP_SENDER_NAME=<YOUR_APP_NAME>
RESEND_API_KEY=<YOUR_RESEND_API_KEY>
```

**Note:** Get your Resend API key from https://resend.com/api-keys

#### 5. MinIO S3 Storage Configuration

```bash
# Storage Backend
STORAGE_BACKEND=s3

# MinIO Credentials (Internal Docker Network)
AWS_ACCESS_KEY_ID=minioadmin
AWS_SECRET_ACCESS_KEY=minioadmin

# MinIO Endpoint
S3_ENDPOINT=http://minio:9000
STORAGE_S3_ENDPOINT=http://minio:9000

# Bucket Configuration
S3_BUCKET=supabasetest
STORAGE_S3_BUCKET=supabasetest

# S3 Settings
S3_FORCE_PATH_STYLE=true
S3_REGION=auto
AWS_DEFAULT_REGION=auto
```

#### 6. GCS Backend (Optional - For MinIO Mirror/Sync)

```bash
# GCS HMAC Credentials (only needed if syncing to Google Cloud Storage)
GCS_ACCESS_KEY=<YOUR_GCS_HMAC_ACCESS_KEY>
GCS_SECRET_KEY=<YOUR_GCS_HMAC_SECRET_KEY>
```

**Note:** These are only needed if you want to sync MinIO to Google Cloud Storage. Get these from Google Cloud Console → Storage → Settings → Interoperability.

#### 7. Edge Functions Configuration

```bash
FUNCTIONS_VERIFY_JWT=false
```

#### 8. Client Application Integration

Your client application needs these environment variables to connect to self-hosted Supabase:

```bash
# Supabase Connection
SUPABASE_URL=<YOUR_SUPABASE_API_URL>  # e.g., http://localhost:8000 or https://api.yourdomain.com
SUPABASE_ANON_KEY=<YOUR_ANON_KEY>  # Same as ANON_KEY from .env file

# Optional: API Keys (if using edge functions)
RESEND_API_KEY=<YOUR_RESEND_API_KEY>
GOOGLE_MAPS_API_KEY=<YOUR_GOOGLE_MAPS_API_KEY>
```

### Docker Compose Override (Optional)
**Location:** `docker-compose.override.yml` in your Supabase Docker directory

You can optionally create this file to provide additional environment variables to services:

```yaml
services:
  storage:
    environment:
      STORAGE_BACKEND: s3
      GLOBAL_S3_BUCKET: ${GLOBAL_S3_BUCKET}
      GLOBAL_S3_ENDPOINT: http://minio:9000
      AWS_ACCESS_KEY_ID: ${AWS_ACCESS_KEY_ID}  # Same as MinIO username
      AWS_SECRET_ACCESS_KEY: ${AWS_SECRET_ACCESS_KEY}  # Same as MinIO password
      FILE_SIZE_LIMIT: "524288000"  # 500MB

  functions:
    environment:
      RESEND_API_KEY: ${RESEND_API_KEY}
      SUPABASE_URL: http://kong:8000
      SUPABASE_SERVICE_ROLE_KEY: ${SERVICE_ROLE_KEY}
```

---

## MinIO Storage Setup

MinIO provides S3-compatible object storage and can sync to Google Cloud Storage. This section covers the complete MinIO setup including Docker configuration, bucket creation, and GCS synchronization.

### MinIO in Docker Compose

MinIO is configured in `docker-compose.yml` as part of the Supabase stack:

```yaml
minio:
  container_name: supabase-minio
  image: minio/minio:latest
  restart: unless-stopped
  ports:
    - "9000:9000"  # API
    - "9001:9001"  # Console
  environment:
    MINIO_ROOT_USER: <YOUR_MINIO_USERNAME>
    MINIO_ROOT_PASSWORD: <YOUR_MINIO_PASSWORD>
  volumes:
    - ./volumes/storage:/data
  command: server /data --console-address ":9001"
```

**Access Points:**
- **MinIO Console:** http://localhost:9001
- **MinIO API:** http://localhost:9000
- **Default Credentials:** `minioadmin` / `minioadmin` (change in production!)

### MinIO in .env Configuration

The `.env` file configures Supabase Storage to use MinIO as the S3 backend:

```bash
# Storage Backend
STORAGE_BACKEND=s3

# MinIO Credentials (Internal Docker Network)
# Use same credentials as MINIO_ROOT_USER and MINIO_ROOT_PASSWORD
AWS_ACCESS_KEY_ID=<YOUR_MINIO_USERNAME>
AWS_SECRET_ACCESS_KEY=<YOUR_MINIO_PASSWORD>

# MinIO Endpoint (Internal Docker Network)
S3_ENDPOINT=http://minio:9000
STORAGE_S3_ENDPOINT=http://minio:9000

# Bucket Configuration
S3_BUCKET=<YOUR_BUCKET_NAME>  # e.g., supabasetest
STORAGE_S3_BUCKET=<YOUR_BUCKET_NAME>

# S3 Settings
S3_FORCE_PATH_STYLE=true
S3_REGION=auto
AWS_DEFAULT_REGION=auto
```

**Note:** The MinIO credentials here must match `MINIO_ROOT_USER` and `MINIO_ROOT_PASSWORD` from docker-compose.yml. Default is `minioadmin` / `minioadmin`.

### Creating MinIO Buckets

After starting Supabase, create the required bucket and set it to public:

```bash
# Create bucket (replace <YOUR_BUCKET_NAME> with your bucket name, e.g., supabasetest)
docker exec supabase-minio mc mb minio/<YOUR_BUCKET_NAME> 2>/dev/null || echo "  Bucket already exists"

# Set public access policy for file downloads
docker exec supabase-minio mc anonymous set public minio/<YOUR_BUCKET_NAME> 2>/dev/null || true

echo "✓ MinIO configured and buckets ready"
```

**What this does:**
- `mc mb` - Make bucket (creates the bucket if it doesn't exist)
- `mc anonymous set public` - Sets the bucket policy to allow public read access
- `2>/dev/null || echo` - Suppresses errors if bucket already exists
- Replace `<YOUR_BUCKET_NAME>` with the same name used in `.env` file (e.g., `supabasetest`)

### Configuring MinIO Client for GCS Sync

To enable synchronization between MinIO and Google Cloud Storage, configure MinIO client aliases.

**Create this script:** `configure-minio-aliases.sh`

```bash
#!/bin/bash
set -e

echo "🔧 Configuring MinIO client aliases..."

# Configure MinIO alias (local MinIO instance)
# Replace credentials with your MINIO_ROOT_USER and MINIO_ROOT_PASSWORD
docker exec supabase-minio mc alias set minio http://localhost:9000 <YOUR_MINIO_USERNAME> <YOUR_MINIO_PASSWORD>

# Configure GCS alias with HMAC credentials
docker exec supabase-minio mc alias set gcs https://storage.googleapis.com \
  <YOUR_GCS_ACCESS_KEY> \
  <YOUR_GCS_SECRET_KEY>

echo "✅ MinIO client aliases configured!"

# Verify aliases
docker exec supabase-minio mc alias list | grep -E "^(minio|gcs)"
```

**How to get GCS HMAC credentials:**
1. Go to Google Cloud Console → Storage → Settings
2. Navigate to "Interoperability" tab
3. Create HMAC keys for your service account
4. Replace `YOUR_GCS_ACCESS_KEY` and `YOUR_GCS_SECRET_KEY` with actual values

**Usage:**
```bash
chmod +x configure-minio-aliases.sh
./configure-minio-aliases.sh
```

### Syncing MinIO to Google Cloud Storage

Once aliases are configured, use the sync script to mirror MinIO bucket to GCS.

**Create this script:** `sync-minio-to-gcs.sh`

```bash
#!/bin/bash
set -e

echo "🔄 Syncing MinIO to GCS..."

# Mirror MinIO bucket to GCS bucket (one-way sync)
# Replace <YOUR_BUCKET_NAME> with your bucket name
docker exec supabase-minio mc mirror \
  --overwrite \
  minio/<YOUR_BUCKET_NAME> \
  gcs/<YOUR_BUCKET_NAME>

echo "✅ Sync complete!"

# Show files in both locations
echo ""
echo "Files in MinIO:"
docker exec supabase-minio mc ls minio/<YOUR_BUCKET_NAME>/

echo ""
echo "Files in GCS:"
docker exec supabase-minio mc ls gcs/<YOUR_BUCKET_NAME>/
```

**What this does:**
- `mc mirror` - Synchronizes all files from MinIO to GCS (one-way)
- `--overwrite` - Replaces existing files in GCS with MinIO versions
- Only uploads new/changed files (incremental sync)

**Usage:**
```bash
# Make script executable
chmod +x sync-minio-to-gcs.sh

# Run sync manually
./sync-minio-to-gcs.sh

# Set up automatic syncing with cron (runs every 15 minutes)
crontab -e
# Add this line:
# */15 * * * * /absolute/path/to/sync-minio-to-gcs.sh >> /var/log/minio-sync.log 2>&1
```

**Important Notes:**
- The sync is **one-way** (MinIO → GCS only)
- Files deleted from MinIO are **not** deleted from GCS
- Ensure your GCS bucket exists before syncing (must match bucket name)
- Use `mc mirror --remove` if you want to delete files from GCS when deleted from MinIO
- Both buckets (MinIO and GCS) should have the same name for simplicity

### Manual MinIO Commands

```bash
# List buckets
docker exec supabase-minio mc ls minio/

# List files in bucket (replace <YOUR_BUCKET_NAME>)
docker exec supabase-minio mc ls minio/<YOUR_BUCKET_NAME>/

# Copy file to bucket
docker exec supabase-minio mc cp /path/to/file minio/<YOUR_BUCKET_NAME>/

# Remove file
docker exec supabase-minio mc rm minio/<YOUR_BUCKET_NAME>/filename

# Mirror entire bucket to GCS
docker exec supabase-minio mc mirror minio/<YOUR_BUCKET_NAME> gcs/<YOUR_BUCKET_NAME>

# Check bucket policy
docker exec supabase-minio mc anonymous get minio/<YOUR_BUCKET_NAME>
```

---

## Edge Functions

Edge functions are serverless Deno functions running on Supabase's edge runtime.

### Function Structure

**Location:** `volumes/functions/` directory in your Supabase setup

```
volumes/functions/
├── main/                    # Main router (ONLY this has serve())
│   └── index.ts
├── function-one/            # Individual functions (NO serve())
│   └── index.ts
├── function-two/
│   └── index.ts
├── function-three/
│   └── index.ts
└── ... (add more functions as needed)
```

### Critical: Export Handler Pattern (No Serve!)

**IMPORTANT:** Individual function files should ONLY export their handler. They must NOT call `serve()`. Only the main router (`main/index.ts`) calls `serve()`.

#### Why This Matters

When individual functions have `serve(handler)` at the bottom, Supabase's edge runtime discovers them as separate endpoints. This causes routing conflicts where:
- URLs route to the wrong function (e.g., `/get-all-users` calls `admin-reset-user-password`)
- Functions get auto-discovered alphabetically instead of by name
- The main router is bypassed entirely

#### ✅ CORRECT - Individual Function File

All function files (except `main/index.ts`) should look like this:

```typescript
import { serve } from "https://deno.land/std@0.190.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2.57.4";

const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Headers": "authorization, x-client-info, apikey, content-type",
};

const handler = async (req: Request): Promise<Response> => {
  // Handle CORS preflight
  if (req.method === "OPTIONS") {
    return new Response(null, { headers: corsHeaders });
  }

  try {
    // Your function logic here
    return new Response(
      JSON.stringify({ success: true, data: "result" }),
      {
        status: 200,
        headers: { "Content-Type": "application/json", ...corsHeaders }
      }
    );
  } catch (error: any) {
    return new Response(
      JSON.stringify({ error: error.message }),
      {
        status: 500,
        headers: { "Content-Type": "application/json", ...corsHeaders }
      }
    );
  }
};

// ✅ Export the handler for main router
export { handler };

// ❌ NEVER do this in individual functions:
// serve(handler); // This breaks routing - only main/index.ts should call serve()
```

#### ❌ WRONG - Individual Function with serve()

```typescript
// DON'T DO THIS - causes routing conflicts!
export { handler };
serve(handler);  // ❌ This makes Supabase discover this as a separate endpoint
```

#### Main Router Structure (main/index.ts)

The main router imports all function handlers and routes requests to them. **This is the ONLY file that calls `serve()`.**

```typescript
import { serve } from "https://deno.land/std@0.168.0/http/server.ts"

// Step 1: Import all function handlers with static imports
import { handler as functionOneHandler } from "../function-one/index.ts"
import { handler as functionTwoHandler } from "../function-two/index.ts"
import { handler as functionThreeHandler } from "../function-three/index.ts"
// Import more functions as needed...

// Step 2: Map URL function names to their handlers
const FUNCTIONS: Record<string, (req: Request) => Promise<Response>> = {
  "function-one": functionOneHandler,
  "function-two": functionTwoHandler,
  "function-three": functionThreeHandler,
  // Add more function mappings as needed...
}

// Step 3: ONLY the main router calls serve()
serve(async (req: Request) => {
  const url = new URL(req.url)
  const pathParts = url.pathname.split("/").filter(Boolean)

  // Extract function name from URL path
  // /functions/v1/get-all-users -> "get-all-users"
  let functionName = pathParts[pathParts.length - 1]

  // Check if function exists
  if (!functionName || !FUNCTIONS[functionName]) {
    return new Response(
      JSON.stringify({
        error: "Function not found",
        available: Object.keys(FUNCTIONS),
        path: url.pathname
      }),
      { status: 404, headers: { "Content-Type": "application/json" } }
    )
  }

  // Execute the function handler
  try {
    const handler = FUNCTIONS[functionName]
    return await handler(req)
  } catch (error) {
    console.error(`Error executing function ${functionName}:`, error)
    return new Response(
      JSON.stringify({ error: "Internal Server Error", message: error.message }),
      { status: 500, headers: { "Content-Type": "application/json" } }
    )
  }
})
```

### Adding a New Edge Function

When you need to add a new edge function, follow these steps:

#### Step 1: Create the Function File

Create a new folder and `index.ts` file in your functions directory:

```bash
mkdir -p volumes/functions/my-new-function
```

**File:** `volumes/functions/my-new-function/index.ts`

```typescript
import { serve } from "https://deno.land/std@0.190.0/http/server.ts";
import { createClient } from "https://esm.sh/@supabase/supabase-js@2.57.4";

const corsHeaders = {
  "Access-Control-Allow-Origin": "*",
  "Access-Control-Allow-Headers": "authorization, x-client-info, apikey, content-type",
};

const handler = async (req: Request): Promise<Response> => {
  if (req.method === "OPTIONS") {
    return new Response(null, { headers: corsHeaders });
  }

  try {
    // Your function logic here
    const supabase = createClient(
      Deno.env.get("SUPABASE_URL") ?? "",
      Deno.env.get("SUPABASE_SERVICE_ROLE_KEY") ?? ""
    );

    // Example: Get request body
    const body = await req.json();

    return new Response(
      JSON.stringify({ success: true, message: "Function executed" }),
      {
        status: 200,
        headers: { "Content-Type": "application/json", ...corsHeaders }
      }
    );
  } catch (error: any) {
    console.error("Error in my-new-function:", error);
    return new Response(
      JSON.stringify({ error: error.message }),
      {
        status: 500,
        headers: { "Content-Type": "application/json", ...corsHeaders }
      }
    );
  }
};

// ✅ Export handler for main router
export { handler };

// ❌ DO NOT call serve(handler) here!
```

#### Step 2: Update main/index.ts

Add your new function to the main router:

```typescript
// 1. Add import at the top with other imports
import { handler as myNewFunctionHandler } from "../my-new-function/index.ts"

// 2. Add mapping in the FUNCTIONS object
const FUNCTIONS: Record<string, (req: Request) => Promise<Response>> = {
  "function-one": functionOneHandler,
  "function-two": functionTwoHandler,
  "function-three": functionThreeHandler,
  "my-new-function": myNewFunctionHandler,  // ← Add this line
}
```

#### Step 3: Restart Functions Container

```bash
# From your Supabase docker directory
docker compose restart functions

# Watch logs to confirm function loaded
docker compose logs functions -f
```

#### Step 4: Test Your New Function

```bash
# Test without auth
curl -X POST http://localhost:8000/functions/v1/my-new-function \
  -H "Content-Type: application/json" \
  -d '{"test": "data"}'

# Test with auth (replace <YOUR_JWT_TOKEN>)
curl -X POST http://localhost:8000/functions/v1/my-new-function \
  -H "Authorization: Bearer <YOUR_JWT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"test": "data"}'
```

### Summary: Function Checklist

When creating or modifying edge functions:

- [ ] Individual functions export `handler` but DO NOT call `serve()`
- [ ] Only `main/index.ts` calls `serve()`
- [ ] New functions are imported in `main/index.ts`
- [ ] New functions are added to the `FUNCTIONS` mapping object
- [ ] Function names in `FUNCTIONS` match the URL endpoint names
- [ ] Restart functions container after changes
- [ ] Test function endpoints to verify routing

### Example Function Endpoints

All functions are accessed via: `http://YOUR_API_URL:8000/functions/v1/FUNCTION_NAME`

**Example:**
```
http://localhost:8000/functions/v1/function-one
http://localhost:8000/functions/v1/function-two
http://localhost:8000/functions/v1/my-new-function
```

The function name in the URL must match the key in the `FUNCTIONS` object in `main/index.ts`.

### DNS Configuration for Edge Functions

Edge functions need to resolve external URLs (deno.land, esm.sh) to fetch dependencies at runtime.

**Required:** Add DNS servers and main service command to docker-compose.yml:

```yaml
functions:
  container_name: supabase-edge-functions
  image: supabase/edge-runtime:v1.69.28
  restart: unless-stopped
  dns:
    - 8.8.8.8      # Google DNS
    - 8.8.4.4      # Google DNS
    - 1.1.1.1      # Cloudflare DNS
  volumes:
    - ./volumes/functions:/home/deno/functions:Z
  command:
    [
      "start",
      "--main-service",
      "/home/deno/functions/main"
    ]
```

**Why this configuration is needed:**

1. **DNS Settings:**
   - Deno runtime imports external modules from URLs at runtime (deno.land, esm.sh)
   - Docker's default DNS (127.0.0.11) may not properly resolve public domains
   - Without DNS configuration, you'll get `{"message":"name resolution failed"}` errors

2. **Main Service Command:**
   - `--main-service /home/deno/functions/main` tells the edge runtime to use the main router
   - This ensures all function requests go through `main/index.ts` instead of individual functions
   - Without this, Supabase will auto-discover individual functions and cause routing conflicts

### Testing Edge Functions

```bash
# Test locally (no auth required)
curl -X POST http://localhost:8000/functions/v1/function-one \
  -H "Content-Type: application/json" \
  -d '{"key": "value"}'

# Test with authentication (replace <YOUR_JWT_TOKEN> with actual token)
curl -X POST http://localhost:8000/functions/v1/function-two \
  -H "Authorization: Bearer <YOUR_JWT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"key": "value"}'

# Test on deployed server (replace <YOUR_SERVER_IP>)
curl -X POST http://<YOUR_SERVER_IP>:8000/functions/v1/function-two \
  -H "Authorization: Bearer <YOUR_JWT_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{"key": "value"}'
```

**How to get a JWT token:**
1. Log in to your app
2. Use browser DevTools → Application → Local Storage
3. Find the Supabase session token
4. Or use: `supabase.auth.getSession()` in your app console

### Restarting Functions After Changes

```bash
# Restart functions container (from your Supabase docker directory)
docker compose restart functions

# Watch logs
docker compose logs functions -f

# Check function is loaded
docker compose logs functions --tail=50 | grep "Listening"
```

---

## Deployment

### Local Development Setup

1. **Start Supabase services:**
   ```bash
   # Navigate to your Supabase docker directory
   cd /path/to/supabase/docker
   docker compose up -d
   ```

2. **Configure MinIO:**
   ```bash
   # Configure MinIO aliases (edit script with your credentials first)
   ./configure-minio-aliases.sh

   # Create required buckets (replace <YOUR_BUCKET_NAME>)
   docker exec supabase-minio mc mb minio/<YOUR_BUCKET_NAME>
   docker exec supabase-minio mc anonymous set public minio/<YOUR_BUCKET_NAME>
   ```

3. **Access services:**
   - Supabase Studio: http://localhost:3000
   - Supabase API: http://localhost:8000
   - MinIO Console: http://localhost:9001

### Production Deployment

1. **Prepare environment files:**
   ```bash
   # Copy and edit environment files
   cp .env.example .env

   # Update with production values:
   # - Change all passwords and secrets
   # - Update API URLs
   # - Configure production database
   ```

2. **Deploy to server:**
   ```bash
   # SSH to server
   ssh root@YOUR_SERVER_IP

   # Clone Supabase self-hosted repository or copy your setup
   git clone https://github.com/supabase/supabase
   cd supabase/docker

   # Copy environment files
   # Edit .env files with production values

   # Start Supabase
   docker compose up -d

   # Configure MinIO (using your script)
   ./configure-minio-aliases.sh

   # Create buckets
   docker exec supabase-minio mc mb minio/<YOUR_BUCKET_NAME>
   docker exec supabase-minio mc anonymous set public minio/<YOUR_BUCKET_NAME>
   ```

3. **Verify edge functions:**
   ```bash
   # Check DNS configuration in docker-compose.yml
   grep -A 3 "dns:" docker-compose.yml

   # Should show:
   #   dns:
   #     - 8.8.8.8
   #     - 8.8.4.4
   #     - 1.1.1.1

   # Verify all individual functions have serve() commented out
   grep -r "^serve(handler)" volumes/functions/*/index.ts
   # Should only return: volumes/functions/main/index.ts

   # Restart functions
   docker compose restart functions

   # Test function
   curl -X POST http://localhost:8000/functions/v1/get-google-maps-key \
     -H "Content-Type: application/json" -d '{}'
   ```

---

## Troubleshooting

### Edge Functions: "name resolution failed"

**Problem:** Functions can't resolve deno.land or esm.sh domains.

**Solution:**
1. Add DNS configuration to docker-compose.yml (see Edge Functions section)
2. Restart functions container:
   ```bash
   docker compose restart functions
   ```

### Edge Functions: Wrong function being called

**Problem:** Calling `/functions/v1/get-all-users` but `admin-reset-user-password` executes instead.

**Root Cause:** Individual function files have `serve(handler)` at the bottom, causing Supabase to discover them as separate endpoints.

**Solution:**
1. Comment out `serve(handler)` in ALL individual function files
2. Keep `serve()` ONLY in `main/index.ts`
3. Restart functions:
   ```bash
   docker compose restart functions
   ```

### MinIO: Cannot access files

**Problem:** 403 Forbidden when accessing uploaded files.

**Solution:**
```bash
# Set bucket to public
docker exec supabase-minio mc anonymous set public minio/supabasetest

# Verify policy
docker exec supabase-minio mc anonymous get minio/supabasetest
```

### MinIO: GCS sync fails

**Problem:** `mc mirror` command fails with authentication error.

**Solution:**
1. Verify GCS HMAC credentials are correct
2. Check bucket exists in GCS
3. Reconfigure alias:
   ```bash
   ./scripts/configure-minio-aliases.sh
   ```

### Database: Connection refused

**Problem:** Cannot connect to PostgreSQL on port 5432.

**Solution:** Port was changed to 5433 to avoid conflicts with local PostgreSQL.
```bash
# Update connection strings to use port 5433
psql -h localhost -p 5433 -U postgres
```

### Port Conflicts

**Problem:** Service fails to start due to port in use.

**Solution:**
```bash
# Find process using port
lsof -i :PORT_NUMBER

# Kill process
kill -9 PID

# Or stop all services first
./stop-all.sh
```

---

## Maintenance Scripts

### Start Supabase
```bash
# Navigate to your Supabase docker directory
cd /path/to/supabase/docker
docker compose up -d
```
Starts all Supabase services including MinIO.

### Stop Supabase
```bash
# Navigate to your Supabase docker directory
cd /path/to/supabase/docker
docker compose down
```
Stops all Supabase containers gracefully.

### Configure MinIO Aliases
Use the configure aliases script (see [MinIO Storage Setup](#configuring-minio-client-for-gcs-sync) section for script content):
```bash
./configure-minio-aliases.sh
```
Sets up MinIO client aliases for local MinIO and GCS.

### Sync to GCS
Use the sync script (see [MinIO Storage Setup](#syncing-minio-to-google-cloud-storage) section for script content):
```bash
./sync-minio-to-gcs.sh
```
Mirrors MinIO bucket to Google Cloud Storage.

### View Logs
```bash
# All Supabase services (from your Supabase docker directory)
docker compose logs -f

# Specific service
docker compose logs -f functions
docker compose logs -f storage
docker compose logs -f db
docker compose logs -f minio
```

### Database Access
```bash
# PostgreSQL shell
docker exec -it supabase-db psql -U postgres

# Run SQL file
docker exec -i supabase-db psql -U postgres < migrations/001_schema.sql
```

### Backup Database
```bash
# Dump database
docker exec supabase-db pg_dump -U postgres postgres > backup.sql

# Restore database
docker exec -i supabase-db psql -U postgres < backup.sql
```

---

## Security Checklist for Production

- [ ] Change all default passwords in `.env`
- [ ] Generate new JWT secrets
- [ ] Use strong PostgreSQL password
- [ ] Enable SSL/TLS for public endpoints
- [ ] Set `DISABLE_SIGNUP=true` after initial setup
- [ ] Configure firewall rules
- [ ] Use environment-specific API keys
- [ ] Enable backups for database
- [ ] Set up monitoring and alerts
- [ ] Review and restrict CORS settings
- [ ] Use secrets management (not plain text .env)

---

## Quick Reference

### URLs
- **Supabase Studio:** http://localhost:3000
- **Supabase API:** http://localhost:8000
- **MinIO Console:** http://localhost:9001
- **MinIO API:** http://localhost:9000

### Credentials
- **Supabase Studio:** Your `DASHBOARD_USERNAME` / `DASHBOARD_PASSWORD` from .env
- **MinIO:** Your `MINIO_ROOT_USER` / `MINIO_ROOT_PASSWORD` from docker-compose.yml (default: `minioadmin` / `minioadmin`)
- **PostgreSQL:** `postgres` / Your `POSTGRES_PASSWORD` from .env

### Important Paths
- **Supabase config:** `.env` file in your Supabase docker directory
- **Edge functions:** `volumes/functions/` directory
- **Docker compose:** `docker-compose.yml` in your Supabase directory

---

## Contributing

If you find issues or have improvements for this guide, please feel free to contribute or reach out.

---

## License

This documentation is provided as-is for reference purposes. Supabase is licensed under Apache 2.0.

---

**Last Updated:** December 2025
**Supabase Version:** Compatible with latest self-hosted deployment
**MinIO Version:** Latest stable
**Deno Runtime:** v1.69.28+
