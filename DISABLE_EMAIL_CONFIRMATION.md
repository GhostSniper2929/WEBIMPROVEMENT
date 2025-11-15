# How to Disable Email Confirmation in Supabase

Follow these steps to allow users to sign up and immediately sign in without email confirmation:

## Step 1: Disable Email Confirmation

1. Go to your Supabase project dashboard: https://supabase.com/dashboard/project/zsnkkscnypadvmjcpboo
2. Click on **Authentication** in the left sidebar
3. Click on **Settings** (or **Providers**)
4. Scroll down to find **Email Auth** settings
5. Find the option **"Enable email confirmations"** or **"Confirm email"**
6. **Turn OFF** or **Uncheck** this option
7. Click **Save**

## Step 2: Verify Settings

After disabling email confirmation:
- Users can sign up and immediately sign in
- No confirmation email will be sent
- Users are automatically authenticated after sign-up

## Alternative: Using SQL (if UI option is not available)

If you can't find the setting in the UI, you can run this SQL in the SQL Editor:

```sql
-- Disable email confirmation requirement
UPDATE auth.config
SET enable_signup = true,
    enable_email_confirmations = false;
```

**Note:** The exact SQL may vary depending on your Supabase version. The UI method above is recommended.

## What This Does

✅ Users can create accounts with email and password
✅ No email confirmation required
✅ Users are automatically signed in after sign-up
✅ All user data (name, email) is saved to Supabase
✅ Users can immediately sign in with their credentials

## Security Note

Disabling email confirmation means anyone with a valid email format can create an account. Make sure you have proper password requirements (minimum 6 characters) and consider adding additional security measures if needed.

