# UII Global website

Public landing page and initial member-workspace interface for UII Global, Universitas Islam Indonesia.

## Deploy with GitHub Pages
1. Open repository **Settings → Pages**.
2. Under Build and deployment, choose **GitHub Actions**.
3. The included workflow publishes the root website on every push to `main`.
4. Wait for the Pages workflow to finish. Expected URL: https://linemindmap.github.io/UIIGlobal/ (confirm the owner Pages domain in repository settings).

## Current scope
- Responsive public landing page, departments, event calendar shell, journal shell and Instagram link.
- Member-login entry point and dashboard role preview.
- Supabase is intentionally not connected.

## Security / production readiness
This is a front-end starter only. Google authentication, authorized email/domain checks, profile onboarding, image uploads, shared calendar/blog data, task assignments, and President/VP approvals are not yet secure or persistent. The preview is not authentication. Do not use it for confidential member information. Implement server-side token verification, database-backed authorization and storage before inviting real members. Client-side role checks are not security controls.
