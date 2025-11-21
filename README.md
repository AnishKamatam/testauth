# Supabase Auth Demo

Hey! This is just a demo project to show you how to set up authorization with Supabase in Next.js. It's pretty straightforward once you see it in action.

## What This Does

Simple login and signup page using Supabase for authentication. That's it! Perfect starting point to understand how auth works.

## Getting It Running

### Step 1: Get Your Supabase Keys

1. Go to [supabase.com](https://supabase.com) and create a free account
2. Create a new project (takes like 2 minutes to spin up)
3. Once it's ready, go to **Settings** > **API**
4. Grab these three things:
   - Project URL
   - `anon` `public` key
   - `service_role` key

### Step 2: Add Your Keys

Open the `.env.local` file and paste your keys:

```env
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url_here
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_anon_key_here
SUPABASE_SERVICE_ROLE_KEY=your_supabase_service_role_key_here
```

### Step 3: Enable Email Auth in Supabase

1. In your Supabase dashboard, go to **Authentication** > **Providers**
2. Make sure **Email** is turned on
3. You can leave everything else as default for now

### Step 4: Run It

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and you should see the login page!

## How It's Set Up

**`lib/supabase.ts`** - This connects your app to Supabase using those keys you added

**`components/AuthForm.tsx`** - The actual login/signup form. It's a single component that switches between login and signup modes

**`app/page.tsx`** - The main page that shows the auth form

That's literally it. Three files to understand and you've got authentication working.

## Try It Out

1. Click "Sign up" and create an account with your email
2. Check your email for the confirmation link (Supabase sends this automatically)
3. Click the link to verify your email
4. Now you can log in with those credentials!

## What's Next?

Once you understand how this works, you can:
- Add protected pages that only logged-in users can see
- Create a user profile/dashboard
- Add password reset functionality
- Try other login methods (Google, GitHub, etc.)

## If Something's Not Working

**"Invalid API key"** - Check that you copied the keys correctly into `.env.local` with no extra spaces

**Not getting confirmation emails** - Check your spam folder, or go to Authentication > Email Templates in Supabase to customize

**Changes not showing up** - Restart the dev server (`npm run dev`) after changing `.env.local`

## Resources

- [Supabase Auth Docs](https://supabase.com/docs/guides/auth) - Official guide
- [Next.js Docs](https://nextjs.org/docs) - If you want to understand the framework better
