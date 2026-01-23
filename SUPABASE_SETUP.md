# Supabase Authentication Setup Guide

This project uses Supabase for user authentication. Follow these steps to set up your Supabase project.

## Step 1: Create a Supabase Project

1. Go to [https://supabase.com](https://supabase.com)
2. Sign up or log in to your account
3. Click "New Project"
4. Fill in your project details:
   - **Name**: Your project name
   - **Database Password**: Choose a strong password (save this!)
   - **Region**: Choose the closest region to your users
5. Click "Create new project" and wait for it to initialize (takes 1-2 minutes)

## Step 2: Get Your API Keys

1. In your Supabase project dashboard, go to **Settings** (gear icon) → **API**
2. You'll find two important values:
   - **Project URL** (under "Project URL")
   - **anon public** key (under "Project API keys")

## Step 3: Configure Environment Variables

1. Create a `.env` file in the root of your project (same level as `package.json`)
2. Add the following variables:

```env
REACT_APP_SUPABASE_URL=your_project_url_here
REACT_APP_SUPABASE_ANON_KEY=your_anon_key_here
```

**Example:**
```env
REACT_APP_SUPABASE_URL=https://abcdefghijklmnop.supabase.co
REACT_APP_SUPABASE_ANON_KEY=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpc3MiOiJzdXBhYmFzZSIsInJlZiI6ImFiY2RlZmdoaWprbG1ub3AiLCJyb2xlIjoiYW5vbiIsImlhdCI6MTYxNjIzOTAyMiwiZXhwIjoxOTMxODE1MDIyfQ.example
```

## Step 4: Configure Supabase Authentication

1. In your Supabase dashboard, go to **Authentication** → **Settings**
2. Under "Site URL", add your development URL: `http://localhost:3000`
3. Under "Redirect URLs", add: `http://localhost:3000/**`
4. **Important - Email Confirmation:**
   - By default, Supabase requires email confirmation before users can login
   - For **development/testing**, you can disable this:
     - Go to **Authentication** → **Settings**
     - Scroll to "Email Auth" section
     - Toggle OFF "Enable email confirmations"
   - For **production**, keep email confirmation enabled for security
   - (Optional) Configure email templates if needed

## Step 5: Start Your Application

1. Make sure your `.env` file is configured correctly
2. Restart your development server:
   ```bash
   npm start
   ```

## Features

- ✅ User Registration
- ✅ User Login
- ✅ Secure password hashing (handled by Supabase)
- ✅ Session management
- ✅ Protected routes
- ✅ User profile management

## Testing

1. **Register a new account:**
   - Go to `/register`
   - Fill in your details
   - Click "Create Account"
   - You should receive a confirmation email (if email confirmation is enabled)

2. **Login:**
   - Go to `/login`
   - Enter your email and password
   - Click "Sign In"

## Troubleshooting

### Error: "Missing Supabase environment variables"
- Make sure your `.env` file exists in the root directory
- Check that variable names start with `REACT_APP_`
- Restart your development server after creating/updating `.env`

### Error: "Invalid API key"
- Double-check your `REACT_APP_SUPABASE_ANON_KEY` in `.env`
- Make sure you're using the "anon public" key, not the "service_role" key

### Users can't register/login
- Check your Supabase project status (should be "Active")
- Verify your API keys are correct
- Check the Supabase dashboard logs for errors

### Error: "Email not confirmed" or 400 Bad Request on Login
- **This is the most common issue!** Supabase requires email confirmation by default
- **Solution 1 (Development):** Disable email confirmation:
  - Go to **Authentication** → **Settings** in Supabase dashboard
  - Toggle OFF "Enable email confirmations"
  - Users can now login immediately after registration
- **Solution 2 (Production):** Keep email confirmation enabled:
  - Users must click the confirmation link in their email before they can login
  - Check spam folder if email not received
  - You can manually confirm users in Supabase dashboard: **Authentication** → **Users** → Select user → "Confirm email"

## Security Notes

- Never commit your `.env` file to version control
- The `.env` file is already in `.gitignore`
- The `anon` key is safe to use in client-side code
- Never expose your `service_role` key in client-side code

## Additional Resources

- [Supabase Documentation](https://supabase.com/docs)
- [Supabase Auth Documentation](https://supabase.com/docs/guides/auth)
- [Supabase JavaScript Client](https://supabase.com/docs/reference/javascript/introduction)

