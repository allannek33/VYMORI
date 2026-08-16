# VYMORI V15 — Auth connection fix

## Root cause
V14 depended on an ES module that imported Supabase from jsDelivr. In the deployed environment, the module did not reliably initialize `window.VYMORI_BACKEND`, so the UI fell back to "Backend à connecter".

## Fix
- Removed the ES-module/CDN dependency for authentication.
- Added a synchronous browser REST adapter using Supabase Auth REST + PostgREST.
- Loads before the main UI script.
- Persists the Supabase session locally and attempts token refresh on 401.
- Keeps the publishable key client-side only.
- Never includes `sb_secret_` or `service_role`.

## Test
1. Deploy this ZIP to Cloudflare Pages.
2. Hard refresh.
3. Sign in with the real account already created.
4. The UI must no longer show "Backend à connecter" for authentication.
