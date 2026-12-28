# Deployment Guide

> Fill this in with the settings and actions actually used. Never include secret values, tokens, passwords, or private keys.

## 1. CI and branch protection
- Workflow file: `.github/workflows/ci.yml`
- Checks configured:
- Branch protection rules on `main`:
- Required status checks:

## 2. API deployment (Render)
- Repository:
- Root directory:
- Build command:
- Start command:
- Health endpoint:
- Environment variable NAMES (not values):
  - `MONGODB_URI`
  - `JWT_SECRET`
  - `WEB_URL`
  - `ENABLED_MODULES`
- Health check result:
- Issues and fixes:

## 3. Web deployment (Vercel)
- Repository:
- Root directory:
- Build command:
- Output directory:
- Rewrite configuration:
- Environment variable NAMES (not values):
  - `VITE_API_URL` (if used by this project)
  - `VITE_ENABLED_MODULES`
- Registration/sign-in verification:
- Issues and fixes:

## 4. Module releases
Record each module separately. Start with all module flags disabled and enable one module at a time.

| Module | API flag enabled | Web flag enabled | Live flow tested | Result / issue |
|---|---|---|---|---|
| Events | | | | |
| Learning | | | | |
| Work | | | | |
| Marketplace | | | | |
| Security | | | | |

## 5. Marketplace test payment
- Paystack test webhook URL:
- Test transaction reference:
- Webhook verification result:
- Duplicate webhook/idempotency test:
- Do not include card details or secrets.

## 6. Live ecosystem journey
| # | Journey step | Evidence / screenshot | Result |
|---|---|---|---|
| 1 | Sign up, join a community, add profile skills | | |
| 2 | RSVP to a community event | | |
| 3 | Complete a course and verify the profile skill | | |
| 4 | Post a gig and inspect skill-based matching | | |
| 5 | Buy a product using a Paystack test payment; confirm seller notification | | |
| 6 | Submit an anonymous report and check its case status privately | | |
| 7 | Officer opens the case; admin checks the audit entry | | |

## 7. Problems and fixes
For every issue, record the symptom, cause, fix, and how you verified the fix.
