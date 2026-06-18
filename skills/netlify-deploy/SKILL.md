---
name: netlify-deploy
description: |
  Run production or preview builds, configure environment variables via CLI, deploy static assets and serverless/edge functions. Use this skill when deploying changes to Netlify, running netlify deploy commands, setting environment variables, or adding functions.
---

# Netlify Deployments & Serverless Functions

This skill guides you through launching preview and production deployments, injecting and managing environment variables via CLI, and scaffolding and building Netlify serverless functions.

## 1. Environment Variable Management

Do not expose sensitive values in your repository. Set them dynamically using Netlify CLI:

```bash
netlify env:set DATABASE_URL "postgresql://user:pass@host/db"
netlify env:set API_SECRET_KEY "supersecret123"
```

Verify configured variables (values are masked in terminal):

```bash
netlify env:list
```

## 2. Serverless & Edge Functions

Netlify supports Javascript, TypeScript, and Go functions under your specified functions directory (usually `netlify/functions`).

Create a basic TypeScript function under `netlify/functions/hello.ts`:

```typescript
import { Context } from "@netlify/functions"

export default async (req: Request, context: Context) => {
  return new Response("Hello from Netlify Serverless Functions!", {
    headers: { "content-type": "text/plain" }
  })
}
```

To run a local development server with functions support:

```bash
netlify dev
```
*This binds to localhost (default port 8888) and proxies requests to your serverless functions under `/.netlify/functions/hello`.*

## 3. Deployment Workflows

Deployments can be executed directly from your local system or triggered automatically via Git integrations.

### Draft / Preview Deployment (Staging)
Test your site's appearance and functionality using a temporary preview URL:

```bash
netlify deploy
```
*Review the Draft Deploy URL returned in terminal.*

### Production Deployment
Commit and deploy all assets and serverless functions directly to your production custom domain:

```bash
netlify deploy --prod
```

## Verification Steps

1. Run local development with functioning APIs:
   ```bash
   curl http://localhost:8888/.netlify/functions/hello
   ```
2. Retrieve the status of the latest deploy:
   ```bash
   netlify status --deployed
   ```
