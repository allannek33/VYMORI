# VYMORI V11 — Supabase connection

Configured:
- Supabase project URL
- Supabase publishable key

Not included:
- `sb_secret_...`
- `service_role`
- database password

The publishable key may be present in the client application. Sensitive keys must remain server-side.

Next implementation step:
1. Load the Supabase client library.
2. Implement real sign-up/sign-in/session handling.
3. Connect profile creation and retrieval.
4. Connect posts, follows, ratings, notifications and messaging through the secured database/RLS.
