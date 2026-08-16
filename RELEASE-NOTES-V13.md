# VYMORI V13

Fixed a real product issue: Settings no longer reports implemented backend features as unavailable.

Connected through Supabase:
- Account/profile editing
- Real session sign-out
- Password reset email
- Password change for authenticated sessions
- Notification preferences
- Algorithm/recommendation preferences
- Public-profile search preference

Added `backend/supabase/migration-v13.sql` for the real `user_settings` table and RLS.

Still intentionally unavailable because they require dedicated infrastructure/server-side operations:
- permanent account deletion
- live streaming
- stories media pipeline
- polls
- advanced recommendation engine
