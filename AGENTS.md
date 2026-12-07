# stress-tips (Daily Calm)

Static email-capture funnel at **stress.stickaroundlife.shop**. Two pages:
`index.html` (signup) and `how-it-works.html` (explains the email series and
lists the calm apps). Same visual language as calm-quote-maker — Georgia
serif, cream `#f8f7f2`, sage accent `#6f8460`.

## Signups

The form POSTs directly to PostgREST on the **shared journal Supabase
project** (`yecqwsngdgtyruobaicd`) using the publishable key — no server
code. Table: `public.stress_tip_subscribers` (insert-only RLS for `anon`,
no select policy so emails can't be listed publicly).

Apply this once in the Supabase SQL editor for project `yecqwsngdgtyruobaicd`:

```sql
create table if not exists public.stress_tip_subscribers (
  id uuid primary key default gen_random_uuid(),
  email text not null,
  source text not null default 'stress.stickaroundlife.shop',
  created_at timestamptz not null default now()
);
alter table public.stress_tip_subscribers enable row level security;
create unique index if not exists stress_tip_subscribers_email_key
  on public.stress_tip_subscribers (lower(email));
create policy "anyone can subscribe"
  on public.stress_tip_subscribers for insert to anon
  with check (length(email) > 3 and position('@' in email) > 1);
```

## Email sequences — TBD

Subscribers are captured but no sender is wired yet. Next step: pick an
email provider (Resend/Loops/etc.), read `stress_tip_subscribers` with the
service role from a server function or cron, and drive the welcome + daily
tip sequences. The "how it works" page documents the intended arc
(breathe → notice → pause → rest) and which apps each email can introduce.

## Deployment

- Vercel project `stress-tips` on team `stick-around-life`, production
  domain `stress.stickaroundlife.shop`. Pushes to `main` deploy production.
- `vercel.json` only sets `cleanUrls` (`/how-it-works`).
- App links on the how-it-works page are hardcoded — update the list there
  as new calm apps ship (marked TBD in a comment).
