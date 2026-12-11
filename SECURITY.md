# Security Policy

MedFlow handles health and payment data, so security reports are taken seriously.

## Reporting a vulnerability

**Please do not open a public issue.** Instead, report it privately:

1. Go to the repository's **Security** tab → **Report a vulnerability**
   ([direct link](https://github.com/Owais-Bhat/doctor-appointment-app/security/advisories/new)).
2. Describe the problem, the affected route or page, and steps to reproduce.
3. Don't include real patient data or live credentials.

You should get a reply within a few days. Once a fix is released, you'll be credited in the advisory unless you prefer not to be.

## Supported versions

Only the latest code on the `master` branch receives security fixes.

## Scope

In scope: the web app in `src/`, its API routes, the Supabase schema and migrations, and the Expo app in `mobile/`.
Out of scope: third-party services themselves (Firebase, Supabase, Razorpay, Daily, Twilio) and self-hosted deployments that changed the security setup described in the README.
