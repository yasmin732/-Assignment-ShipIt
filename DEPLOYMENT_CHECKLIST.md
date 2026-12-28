# Deployment checklist

- [ ] Confirm repository contains the real API, web app, and module source code.
- [ ] Add and verify CI workflow using the project's actual commands.
- [ ] Configure branch protection on `main`.
- [ ] Deploy API to Render with production-only secrets.
- [ ] Confirm `/api/health` returns a healthy response.
- [ ] Deploy web app to Vercel and verify API rewrite.
- [ ] Set `WEB_URL` in Render to the deployed web address.
- [ ] Start with all module flags disabled.
- [ ] Enable and test Events.
- [ ] Enable and test Learning.
- [ ] Enable and test Work.
- [ ] Enable and test Marketplace with Paystack test mode.
- [ ] Enable and test Security.
- [ ] Run the full ecosystem journey.
- [ ] Complete root and module documentation with verified facts.
- [ ] Add screenshots and real pull request links.
- [ ] Prepare and rehearse the 7-minute demo.

Important: this pack is a documentation scaffold, not a deployed application. It does not contain your team's source code, real environment settings, or proof that deployment/tests passed.
