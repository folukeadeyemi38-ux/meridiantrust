# Meridian — Production Deployment Guide

This guide takes you from a fresh clone to a fully operational production deployment in approximately 20 minutes.

---

## Prerequisites

- Node.js 18 or later
- A [Supabase](https://supabase.com) account and project
- A [Resend](https://resend.com) account with a verified sending domain
- A [PostHog](https://posthog.com) account
- A [Vercel](https://vercel.com) account

---

## Step 1 — Run the Database Migration

1. Open your [Supabase project](https://app.supabase.com) and go to **SQL Editor**.
2. Paste the contents of `sql/001_create_waitlist.sql` and click **Run**.
3. Verify the table was created:

```sql
SELECT column_name, data_type
FROM information_schema.columns
WHERE table_name = 'waitlist'
ORDER BY ordinal_position;
```

You should see 10 columns: `id`, `name`, `email`, `company`, `role`, `framework`, `number_of_agents`, `runtime_challenge`, `use_case`, `created_at`.

---

## Step 2 — Configure Environment Variables

Copy `.env.example` to `.env.local`:

```bash
cp .env.example .env.local
```

Fill in every value:

| Variable | Where to find it |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase Dashboard → Project Settings → API → Project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase Dashboard → Project Settings → API → anon/public key |
| `SUPABASE_SECRET_KEY` | Supabase Dashboard → Project Settings → API → service_role key |
| `SUPABASE_JWKS_URL` | `https://<project-ref>.supabase.co/auth/v1/.well-known/jwks.json` |
| `RESEND_API_KEY` | [resend.com/api-keys](https://resend.com/api-keys) |
| `NEXT_PUBLIC_POSTHOG_KEY` | PostHog → Project Settings → API Keys |
| `NEXT_PUBLIC_POSTHOG_HOST` | `https://us.i.posthog.com` (or your self-hosted URL) |
| `CRON_SECRET` | Any random string: `openssl rand -hex 32` |

> **Security**: `SUPABASE_SECRET_KEY` and `RESEND_API_KEY` are server-only. They must never have the `NEXT_PUBLIC_` prefix. They are only used in `/api/*` route handlers that run in Node.js on the server.

---

## Step 3 — Configure Resend

1. Go to [resend.com](https://resend.com) and add your sending domain (e.g. `meridian.dev`).
2. Follow the DNS verification steps.
3. Once verified, confirmation emails will send from `hello@meridian.dev`.

> Until your domain is verified, Resend will only send to addresses you've manually verified. For testing, verify your own email address in the Resend dashboard.

---

## Step 4 — Local Development

```bash
# Install dependencies
npm install

# Start dev server
npm run dev
```

Open [http://localhost:3000](http://localhost:3000). The site is fully functional:
- Submitting the beta form saves to Supabase and sends a confirmation email
- PostHog events fire immediately

---

## Step 5 — Deploy to Vercel

### Option A — Vercel CLI

```bash
npm install -g vercel
vercel --prod
```

### Option B — Vercel Dashboard

1. Push this repository to GitHub.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Set the framework preset to **Next.js**.

### Add Environment Variables in Vercel

In your Vercel project → **Settings → Environment Variables**, add every variable from `.env.example` with real values.

> Add `SUPABASE_SECRET_KEY` and `RESEND_API_KEY` only to the **Production** and **Preview** environments. Never expose them.

---

## Step 6 — Weekly Report Cron Job

The weekly report is configured in `vercel.json`:

```json
{
  "crons": [
    {
      "path": "/api/weekly-report",
      "schedule": "0 9 * * 0"
    }
  ]
}
```

This fires every **Sunday at 09:00 UTC**.

Vercel automatically sends `Authorization: Bearer <CRON_SECRET>` with each invocation. The API route validates this header.

**To test the cron manually:**

```bash
curl -H "Authorization: Bearer YOUR_CRON_SECRET" \
  https://your-domain.vercel.app/api/weekly-report
```

You should receive a JSON response and an email to `folukeadeyemi38@gmail.com` within seconds.

---

## Step 7 — Verify the Full Flow

1. Visit your deployed site and click **Request Beta Access**
2. Fill in the form and submit
3. Check Supabase → Table Editor → `waitlist` — your row should appear
4. Check your email — you should receive the confirmation email
5. Check PostHog → Activity — you should see `waitlist_submitted` and other events
6. Trigger the cron manually and verify the weekly email with `.xlsx` attachment

---

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/waitlist` | Submit a beta access application |
| `GET` | `/api/weekly-report` | Generate and email the weekly report (Cron + manual) |

### POST `/api/waitlist`

**Request body:**
```json
{
  "name": "Ada Lovelace",
  "email": "ada@acme.ai",
  "company": "Acme AI",
  "role": "CTO / VP Engineering",
  "framework": "LangChain",
  "number_of_agents": "6–20",
  "runtime_challenge": "Agents sending emails without approval",
  "use_case": "Customer support automation"
}
```

**Responses:**
- `200` — Success. Row saved, confirmation email sent.
- `400` — Validation error. `{ "error": "..." }`
- `409` — Duplicate email. `{ "error": "This email is already registered..." }`
- `500` — Server error. `{ "error": "..." }`

---

## Project Structure

```
meridian/
├── app/
│   ├── api/
│   │   ├── waitlist/
│   │   │   └── route.ts          # POST /api/waitlist
│   │   └── weekly-report/
│   │       └── route.ts          # GET /api/weekly-report (Cron)
│   ├── layout.tsx
│   └── page.tsx
├── lib/
│   ├── supabase.ts               # DB clients (public + admin)
│   ├── email.ts                  # Resend email helpers
│   ├── xlsx.ts                   # ExcelJS spreadsheet builder
│   └── validate.ts               # Input validation
├── public/
│   └── meridian.html             # Complete frontend (all 7 pages)
├── sql/
│   └── 001_create_waitlist.sql   # Database migration
├── .env.example                  # Environment variable template
├── .gitignore
├── next.config.js
├── package.json
├── tsconfig.json
└── vercel.json                   # Cron job configuration
```

---

## Security Notes

- `SUPABASE_SECRET_KEY` and `RESEND_API_KEY` are **never** sent to the browser
- The `waitlist` table has Row Level Security enabled — anonymous clients can `INSERT` only, never `SELECT`
- The `/api/weekly-report` endpoint is protected by `CRON_SECRET`
- All API routes return `Cache-Control: no-store`
- Inputs are sanitised (null byte removal, length limits) before database insertion
- Duplicate emails are rejected at the database constraint level (not just application level)

---

## Troubleshooting

**Form submits but nothing appears in Supabase**
→ Check that `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are set correctly in Vercel.
→ Check the Vercel function logs for errors from `/api/waitlist`.

**Confirmation email not arriving**
→ Verify your Resend domain is confirmed (green checkmark in Resend dashboard).
→ Check Resend → Logs for delivery status.
→ Confirmation email failure does not fail the signup — check Supabase first.

**Weekly report not sending**
→ Verify `CRON_SECRET` is set in Vercel.
→ Test manually with the curl command above.
→ Check Vercel → Functions → Logs for the `weekly-report` function.

**PostHog events not appearing**
→ Events appear in PostHog within 1–2 minutes.
→ Check PostHog → Activity → Live Events while submitting the form.
