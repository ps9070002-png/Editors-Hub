# Editors Hub — MVP starter

This is the first responsive frontend prototype for Editors Hub.

## Preview
Open `index.html` in a browser. Editor search, category filtering, price sorting, and the join modal work locally. Sample profiles and form are demo-only.

## Deploy free (static preview)
1. Create a GitHub account and a new repository.
2. Upload `index.html`.
3. In repository Settings → Pages, enable deployment from the main branch.
4. Your site will be public at `https://YOURNAME.github.io/REPOSITORY/`.

You can also deploy the folder to Netlify or Vercel by importing the repository.

## Backend next
`supabase_schema.sql` is a starter schema for Supabase. Create a Supabase project, run the SQL in SQL Editor, then connect auth and frontend to the project using the public anon key. Never put the service-role key in frontend code.

## Not live yet
Authentication, persistent profile submissions, messaging, job offers, real order lifecycle, file storage, moderation/admin, and real payments are not wired in this prototype. Split payouts/10% marketplace commission require a payment provider's marketplace onboarding and approval (e.g. Razorpay Route/Cashfree Easy Split), KYC, and server-side integration. Do not collect real payments until this is implemented and tested.
