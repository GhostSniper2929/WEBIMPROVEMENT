# Supabase Setup Guide for Kinetiq

## Step 1: Get Your Supabase Credentials

1. Go to your Supabase project dashboard: https://supabase.com/dashboard
2. Select your project
3. Go to **Settings** > **API**
4. Copy the following:
   - **Project URL** (this is your `NEXT_PUBLIC_SUPABASE_URL`)
   - **anon public** key (this is your `NEXT_PUBLIC_SUPABASE_ANON_KEY`)

## Step 2: Set Up Environment Variables

1. Create a `.env.local` file in the root of your project
2. Add your Supabase credentials:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_project_url_here
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key_here
```

3. Replace the placeholder values with your actual Supabase credentials

## Step 3: Run the SQL Schema

1. Go to your Supabase project dashboard
2. Click on **SQL Editor** in the left sidebar
3. Click **New Query**
4. Copy the entire contents of `supabase-schema.sql`
5. Paste it into the SQL Editor
6. Click **Run** (or press Cmd/Ctrl + Enter)

This will create:
- `user_profiles` table - stores student profile information
- `learning_progress` table - tracks progress through AI modules
- `study_sessions` table - records study session history
- `user_projects` table - stores student AI projects portfolio
- Automatic triggers to create profiles when users sign up
- Row Level Security policies to protect user data

## Step 4: Configure Authentication

1. In Supabase dashboard, go to **Authentication** > **Settings**
2. Under **Site URL**, add: `http://localhost:3001` (or your production URL)
3. Under **Redirect URLs**, add:
   - `http://localhost:3001/auth/callback`
   - `http://localhost:3001/dashboard`
   - (Add your production URLs when deploying)

## Step 5: Disable Email Confirmation (IMPORTANT!)

**This step is required so users can sign up and immediately sign in without email confirmation.**

1. In Supabase dashboard, go to **Authentication** > **Settings**
2. Scroll down to find **Email Auth** settings
3. Find the option **"Enable email confirmations"** or **"Confirm email"**
4. **Turn OFF** or **Uncheck** this option
5. Click **Save**

**Why?** By default, Supabase requires users to confirm their email before they can sign in. Disabling this allows users to create accounts and immediately start using the platform.

See `DISABLE_EMAIL_CONFIRMATION.md` for detailed instructions.

## Step 6: Test the Setup

1. Restart your development server: `npm run dev`
2. Navigate to `http://localhost:3001/auth`
3. Try creating a new account
4. Check your Supabase dashboard > **Authentication** > **Users** to see the new user

## What's Included

✅ Sign up and login pages with glassmorphism styling
✅ Automatic user profile creation
✅ Progress tracking system
✅ Study session logging
✅ AI projects portfolio
✅ Secure Row Level Security policies
✅ All "Get Started" buttons now link to `/auth`

## Next Steps

After users sign up, you can:
- Track their learning progress in the `learning_progress` table
- Store their AI projects in the `user_projects` table
- Log their study sessions in the `study_sessions` table
- Customize their profile in the `user_profiles` table

