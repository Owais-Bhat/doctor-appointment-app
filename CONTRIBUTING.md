# Contributing to MedFlow

Thanks for your interest in MedFlow! It's a free, self-hostable doctor appointment platform for small clinics, and contributions of every size are welcome — bug reports, docs fixes, tests, and new features.

## Ways to help

- **Report a bug:** open an issue with steps to reproduce, what you expected, and what happened. Screenshots help.
- **Suggest a feature:** open an issue describing the problem it solves for patients, doctors, or clinic admins.
- **Improve docs:** setup guides, screenshots, and translations are especially useful.
- **Write code:** look for issues labelled `good first issue` or `help wanted`, or open an issue first to discuss a larger change.

## Local setup

```bash
git clone https://github.com/Owais-Bhat/doctor-appointment-app.git
cd doctor-appointment-app
npm install
cp .env.example .env.local   # fill in the values you have
npm run dev                  # http://localhost:3000
```

- Without Supabase credentials, local development stores data in `db.json`, so you can start without a database.
- Sign-in needs a Firebase project (the free plan is enough).
- Payments, video, SMS and AI features are optional — the app runs without their keys.
- The Expo patient app lives in `mobile/` — see `mobile/README.md`.

> **Note:** this project uses Next.js 16, which has breaking changes from older versions. Check the guides in `node_modules/next/dist/docs/` before changing routing, data fetching or config.

## Making a change

1. Fork the repo and create a branch from `master`:
   `git checkout -b fix/short-description`
2. Keep the change focused — one fix or feature per pull request.
3. Run the checks before you push:
   ```bash
   npm run lint
   npm run build
   ```
4. Open a pull request that explains **what** changed and **why**. Link the issue it fixes (e.g. `Fixes #12`) and add screenshots for UI changes.

## Guidelines

- **TypeScript** for all new code in `src/`.
- **UI:** reuse the primitives in `src/components/ui/` and follow `design/` and `docs/` for the design system.
- **Security matters — this app handles health and payment data:**
  - Never commit secrets or `.env.local`. Use `.env.example` for new variable names.
  - API routes must verify the Firebase ID token and check the user's role (see `src/lib/api-auth`).
  - New Supabase tables need Row Level Security policies.
- **Database changes:** add a new numbered file in `supabase/migrations/` and update `supabase/schema.sql`.

## Using AI tools

AI assistants (Claude, Copilot, Cursor, ...) are welcome here, but you are responsible for what you submit:

- Read and understand every line before opening a pull request, and be ready to explain it in review.
- Run the app and test the change yourself — don't rely on the AI saying it works.
- Keep AI-assisted PRs small and focused; large, untested AI-generated PRs will be closed.
- Mention in the PR description if a significant part was AI-generated.

## Reporting a security issue

Please **do not** open a public issue for security problems. See [SECURITY.md](SECURITY.md) for how to report them privately.

## Code of Conduct

Everyone taking part is expected to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

## License

By contributing, you agree that your contributions will be licensed under the [MIT License](LICENSE).
