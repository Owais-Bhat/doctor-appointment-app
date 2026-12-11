## What does this change?

<!-- A short description. Link the issue it fixes, e.g. "Fixes #12". -->

## How did you test it?

<!-- Steps you followed, which portal/role you used, screenshots for UI changes. -->

## Checklist

- [ ] `npm run lint` passes for the files I changed
- [ ] `npm run build` passes
- [ ] No secrets, `.env.local` or real patient data in the diff
- [ ] New API routes verify the Firebase token and the user's role (`src/lib/api-auth.ts`)
- [ ] Database changes have a new file in `supabase/migrations/` and `supabase/schema.sql` is updated
- [ ] If I used AI tools, I have read, understood and tested every line I'm submitting
