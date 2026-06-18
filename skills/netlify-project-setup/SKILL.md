---
name: netlify-project-setup
description: |
  Authenticate with Netlify CLI, initialize or link local code to a Netlify site, and configure basic routing/redirect configurations. Use this skill when the user mentions logging into Netlify, linking a workspace, initializing a new site, or editing netlify.toml.
---

# Netlify Project Setup & Authentication

This skill guides you through authenticating with the Netlify CLI, linking local code directories to Netlify web projects, and defining build configurations using `netlify.toml`.

## Prerequisites

- **Netlify CLI**: Must be installed globally or locally:
  ```bash
  npm install -g netlify-cli
  ```
- **Netlify Account**: Ensure you have an active account on [netlify.com](https://www.netlify.com).

## 1. Authentication

Authenticate your local terminal with Netlify. This opens a browser window requesting authorization:

```bash
netlify login
```

If running in a headless or automated environment, obtain a personal access token from your Netlify user settings and set it as an environment variable:

```bash
export NETLIFY_AUTH_TOKEN="your_personal_access_token"
```

Verify authentication status:

```bash
netlify status
```

## 2. Initialize or Link a Site

To link a local workspace to an existing Netlify site or create a new one:

### Option A: Create and initialize a new Netlify site
```bash
netlify init
```
*Follow the interactive prompts to link with git, choose your team, and select a site name.*

### Option B: Link to an existing Netlify site
```bash
netlify link
```
*Choose to link by Name, API ID, or Git Repository.*

## 3. Configure netlify.toml

Create a `netlify.toml` file in your project root to version-control build, routing, and redirects settings.

```toml
[build]
  # Directory containing the deployable static assets (relative to root)
  publish = "public"
  # Command to compile your assets
  command = "hugo --gc --minify"
  # Directory where your serverless functions live
  functions = "netlify/functions"

[dev]
  # Port Netlify dev server will bind to
  port = 8888
  # Target command to run your local dev server
  command = "hugo server"

[[redirects]]
  # Basic rewrite to support Single Page Applications (SPA) router
  from = "/*"
  to = "/index.html"
  status = 200
```

## Verification Steps

1. Verify Netlify account connection:
   ```bash
   netlify status
   ```
2. Validate local `netlify.toml` configuration syntax:
   ```bash
   netlify build --dry
   ```
