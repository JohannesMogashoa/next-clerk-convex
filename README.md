# Next.js + Clerk + Convex Reference

A full-stack reference/starter for wiring **Next.js**, **Convex**, and **Clerk** together with authenticated user synchronisation.

This repository is intentionally an integration reference rather than a domain-specific product.

## Stack

- Next.js 16 + React 19
- TypeScript
- Convex
- Clerk
- Clerk webhooks via Svix
- Tailwind CSS 4
- Zod
- shared environment validation

## What it demonstrates

- Clerk sign-in and sign-up routes;
- Clerk provider integration in a Next.js App Router application;
- Convex as the application backend/database;
- Clerk -> Convex authentication through a Convex JWT template;
- webhook-based user synchronisation into Convex;
- a reusable provider/setup pattern for authenticated Convex applications.

## Getting started

```bash
npm install
npm run dev
```

Create the environment values required by Clerk and Convex. The key integration step is creating a Clerk JWT template for Convex and configuring its issuer in the Convex deployment.

For user synchronisation, configure the Clerk webhook to target the Convex HTTP endpoint defined in `convex/http.ts`, then add the webhook signing secret to the Convex environment.

## Repository purpose

Use this project as a reference when bootstrapping an application that needs Clerk identity with Convex data/functions. It is not intended to represent a finished end-user product; product-specific routes and domain logic should be built in a separate application or added deliberately on top of this foundation.
