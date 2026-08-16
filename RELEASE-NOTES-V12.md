# VYMORI V12 — Supabase configuration path fix

The previous V11 had the configuration file in the wrong location and used property
names that did not match the browser backend adapter.

V12 fixes:
- `backend/config.js` now exists where `index.html` loads it;
- property names match `vymori-backend.js`;
- the publishable key is used only client-side;
- no `sb_secret_` or service-role key is included;
- real Supabase Auth can now initialize.

Next: test account creation and sign-in against the already-installed SQL schema.
