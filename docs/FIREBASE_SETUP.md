# Firebase Environment Setup

This document describes how to configure and switch between Firebase environments for the Stay Delivered web admin portal.

## Overview

The project supports two Firebase environments:

| Environment | Project ID | Purpose |
|-------------|------------|---------|
| **Staging** | stay-delivered-staging | Development and testing |
| **Production** | stay-delivered-production | Live production environment |

## Quick Start

1. **Install dependencies**:
   ```bash
   pnpm install
   ```

2. **Switch to staging environment**:
   ```bash
   npm run env:staging
   ```

3. **Start development server**:
   ```bash
   npm run dev
   ```

## Environment Files

| File | Purpose | Git Status |
|------|---------|------------|
| `.env.example` | Template with all required variables | Committed |
| `.env.staging` | Staging Firebase configuration | Gitignored |
| `.env.production` | Production Firebase configuration | Gitignored |
| `.env.local` | Active environment (copied from staging/production) | Gitignored |

## Switching Environments

### Switch to Staging
```bash
npm run env:staging
```

### Switch to Production
```bash
npm run env:production
```

### Check Current Environment
```bash
npm run env:check
```

### Development with Specific Environment
```bash
# Start dev server with staging
npm run dev:staging

# Start dev server with production
npm run dev:production
```

## Environment Variables Reference

| Variable | Description |
|----------|-------------|
| `NEXT_PUBLIC_FIREBASE_API_KEY` | Firebase Web API Key |
| `NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN` | Firebase Auth domain |
| `NEXT_PUBLIC_FIREBASE_PROJECT_ID` | Firebase Project ID |
| `NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET` | Firebase Storage bucket |
| `NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID` | FCM Sender ID |
| `NEXT_PUBLIC_FIREBASE_APP_ID` | Firebase App ID |
| `NEXT_PUBLIC_FIREBASE_MEASUREMENT_ID` | Google Analytics Measurement ID |
| `NEXT_PUBLIC_FIREBASE_ENV` | Environment identifier (staging/production) |

## Firebase Project Details

### Staging Environment
- **Project Name**: Stay Delivered Staging
- **Project ID**: `stay-delivered-staging`
- **Project Number**: 684885335442
- **Console**: https://console.firebase.google.com/project/stay-delivered-staging

### Production Environment
- **Project Name**: Stay Delivered Production
- **Project ID**: `stay-delivered-production`
- **Project Number**: 832456650816
- **Console**: https://console.firebase.google.com/project/stay-delivered-production

## Security Notes

1. **Never commit `.env.local`, `.env.staging`, or `.env.production`** - These files are gitignored for a reason.

2. **Firebase API keys are safe to expose** - Firebase security is handled by Security Rules, not API key secrecy. However, keep other secrets (like service account keys) private.

3. **Always verify your environment** before running destructive operations or deployments. Use `npm run env:check` to confirm.

4. **Production access should be limited** - Not all developers need production credentials.

## Troubleshooting

### "File not found" when switching environments
Ensure `.env.staging` and `.env.production` exist in the project root. If they're missing, create them from `.env.example`.

### Wrong environment after switching
1. Stop the dev server
2. Run `npm run env:staging` or `npm run env:production`
3. Restart the dev server

### Environment not loading
Next.js caches environment variables. Restart the dev server after switching environments.

## Claude Code Integration

Use the `/firebase-env` skill to quickly check which environment is active:

```
/firebase-env
```

This will display the current Firebase project and environment details.
