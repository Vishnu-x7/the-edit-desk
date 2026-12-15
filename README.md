# THE edit desk — marketplace starter

**Tagline:** Where raw footage meets the right cut.

This is a deployable Next.js + Supabase starter for a public editor/client marketplace. It is more than a static mock-up, but it is not yet a complete production marketplace. It currently includes a public landing page, Supabase email/password signup and login, adult age gate, public editor directory, public project directory, authenticated client project posting, and a basic authenticated dashboard. The SQL schema also lays foundations for applications, conversations and messages with row-level security.

## Requirements
- Node.js 20.9+
- A Supabase project
- A Vercel account (or another Node.js host)

## Run locally
1. Install Node.js.
2. In this folder run `npm install`.
3. Copy `.env.example` to `.env.local`.
4. In Supabase, open **Project Settings → API** and copy the Project URL and publishable/anon key into `.env.local`.
5. Open Supabase **SQL Editor**, paste and run `supabase/schema.sql`.
6. In Supabase Authentication → URL Configuration, set the local site URL to `http://localhost:3000` and add your eventual public domain to redirect/site URL allow-lists.
7. Run `npm run dev` and open `http://localhost:3000`.

## Publish it publicly
1. Create a GitHub repository and upload this project (do not upload `.env.local`).
2. Import the repository into Vercel and select Next.js.
3. Add `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` in Vercel Project → Settings → Environment Variables.
4. Deploy. Vercel will provide a public `*.vercel.app` address.
5. Add that exact address to Supabase Authentication URL Configuration. A custom domain is optional and generally costs money.

## Important security and launch notes
- Never put a Supabase service-role key in browser code or commit secrets to GitHub.
- Demo/sample profiles from the earlier static prototype are not real people. This database-backed directory only displays actual profiles in the database.
- Do not claim a member is verified until an actual review process is implemented. Only platform administrators should change verification status.
- Payments, escrow, payouts, identity verification, paid trials, file uploads, watermarked video previews, time-coded review, licensing checks, subscriptions, call scheduling and production chat UI still require integrations and testing. The schema includes a secure starting point for conversations/messages but the user interface and realtime delivery are not implemented yet.
- For payments, select a marketplace-capable provider that supports your business location and split payouts. Do not collect card/bank details yourself. Legal, tax, privacy, consumer-protection and age requirements must be reviewed before accepting paid work. Do not describe milestone payment handling as escrow unless the provider and legal arrangement truly provide regulated escrow.
- This starter intentionally restricts account creation to adults (18+) for the initial paid-work marketplace. Have a qualified reviewer check the age, privacy, moderation and safety policies before launch.
- Configure rate limits, CAPTCHA/bot protection, email confirmation, backups, storage policies, moderation/reporting and monitoring before public promotion.

## Planned next modules
Editor profile editing and portfolio media; project applications; participant-only messaging UI; call requests; secure storage with signed URLs; revision/version records; time-coded review; watermark pipeline; asset licence declarations; admin verification/moderation; payment provider integration and milestone state machine.
