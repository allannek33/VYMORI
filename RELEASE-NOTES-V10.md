# VYMORI V10 — Backend foundation

Started the real-product transition.

## Added
- Supabase Auth adapter for real account creation and login
- Postgres production schema
- Profiles, posts, follows, ratings, rating audit, likes, comments
- Notifications, conversations and messages foundation
- Storage avatar bucket + policies
- Country-specific majority-age configuration table
- Server-side reputation RPC with the validated 1–5 impact rules
- RLS policies on exposed tables
- Backend setup guide

## Important
No fake account or seeded social data was added.
Without a Supabase project URL and publishable key, the PWA stays honest and reports that the backend is not connected.
