---
name: firebase-env
description: Check and display which Firebase environment (staging/production) is currently active
---

# Firebase Environment Check

Check which Firebase environment is currently active for the Stay Delivered project.

## Available Environments

### Staging
- **Project Name**: Stay Delivered Staging
- **Project ID**: `stay-delivered-staging`
- **Project Number**: 684885335442

### Production
- **Project Name**: Stay Delivered Production
- **Project ID**: `stay-delivered-production`
- **Project Number**: 832456650816

## Instructions

When this skill is invoked:

1. Read the `.env.local` file in the project root
2. Look for the `NEXT_PUBLIC_FIREBASE_PROJECT_ID` value
3. Report which environment is active:
   - If `stay-delivered-staging` → **STAGING** environment
   - If `stay-delivered-production` → **PRODUCTION** environment
   - If file not found → Inform user to run `npm run env:staging` or `npm run env:production`

4. Display the full Firebase configuration for the active environment

## Switching Environments

To switch environments, use these commands:
- `npm run env:staging` - Switch to staging
- `npm run env:production` - Switch to production
- `npm run env:check` - Check current environment
