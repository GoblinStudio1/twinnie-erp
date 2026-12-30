<div align="center">

<img src="goblin-project-logo.svg" alt="Twinie Mtumba Store icon" width="112" />

# Twinie ERP

**Retail operations for Twinie Mtumba Store**

A Swahili-first sales, stock and working-capital dashboard for day-to-day mtumba retail.

<img src="goblin-studio.webp" alt="Goblin Studio" width="38" />

**Built by Goblin Studio** · From idea to production

</div>

---

## Overview

Twinie ERP is a browser-based retail management application. It brings operational records into a mobile-friendly workspace, with distinct owner and cashier workflows and a Supabase-backed shared state. The source includes progressive web app files, database access policies and owner sale notification functions.

## What the source includes

| Area | Implemented in the source |
| --- | --- |
| Sales operations | Sales records, summaries and recent activity |
| Stock | Inventory monitoring and stock-related dashboard information |
| Finance overview | Working-capital and cash-related summaries |
| Access | Owner and cashier profiles, password-reset and account controls |
| Progressive web app | Installable manifest, original app icon and service worker |
| Notifications | Owner sale notification subscriptions and Supabase Edge Function |
| Operational protection | Database policies, rate-limiting logic and backup workflow |

> These are source-level capabilities. Verify deployment configuration, access policies and every transaction flow in an isolated environment before relying on them in daily operations.

## Technology

- **Frontend:** HTML, CSS and JavaScript
- **Data and authentication:** Supabase Auth and PostgreSQL
- **Server-side functions:** Supabase Edge Functions (TypeScript)
- **Deployment configuration:** Vercel
- **PWA:** Web App Manifest, Service Worker and Web Push

## Repository layout

```text
public/                     Browser application and PWA assets
  index.html                Main ERP workspace
  supabase-config.js        Browser connection configuration
  manifest.webmanifest      PWA manifest
  sw.js                     Service worker
supabase/
  schema.sql                Database schema and access policies
  migrations/               Additive database migrations
  functions/                Notification and account-management functions
  PWA-PUSH-SETUP.md         Owner notification setup
docs/                       Protection and operational guidance
.github/workflows/          Encrypted database backup workflow
vercel.json                 Deployment security headers
```

## Local development

1. Create a dedicated development or staging Supabase project.
2. Configure the browser client in `public/supabase-config.js` to use **only that isolated project** and its public client key. Never place service-role credentials in a browser file.
3. Review `supabase/schema.sql` and the migrations before applying them to the development database.
4. Serve the public directory locally:

   ```sh
   python3 -m http.server 8080 --directory public
   ```

5. Open `http://localhost:8080` and test with fictional stock and sales, using authorized test profiles.

### Owner notifications

See [PWA and owner sale alerts](supabase/PWA-PUSH-SETUP.md). VAPID credentials belong in protected server configuration; notifications and service-worker installation should be tested on the intended devices over HTTPS.

## Deployment and maintenance

Use the existing Vercel configuration as the deployment starting point, but confirm the project, custom domain, environment settings and database ownership before publishing. Do not reset sales, stock or authentication data during migration. The [protection operations guide](docs/protection-operations.md) documents the intended backup and hardening practices.

## Project status

The recovered source contains the application, schema, migrations, PWA assets and deployment configuration. Live database access, end-to-end transactions and notification delivery are not verified by this documentation.

---

<div align="center">

<img src="goblin-studio.webp" alt="Goblin Studio logo" width="52" />

**GOBLIN STUDIO** · From idea to production

Software development · Digital products · Business operations

</div>
