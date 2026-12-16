---
name: "saas-entitlements"
description: "Use when building or changing a SaaS app where customers get features by subscription plan or per-feature add-ons (access what you pay for), especially on Supabase with M-Pesa or Stripe billing."
---

# SaaS Entitlements: access what you pay for

Build tiered and per-feature subscriptions so every customer can use exactly what they pay for, nothing more, and loses access cleanly when payment lapses. Default stack: React + Vite + TypeScript, Supabase (Postgres, Auth, RLS, Edge Functions), billing via M-Pesa Daraja (Ratiba standing orders or STK Push) or Stripe.

## Core rules

1. **Entitlements are data, not code.** Never write `if (plan === 'pro')`. Check a feature key: `can('reports.export')`. Plans change; feature keys don't.
2. **The server decides.** UI hiding is a convenience. Enforce in Postgres RLS and in Edge Functions. A user calling the API directly must hit the same wall.
3. **Billing writes, the app reads.** Only payment webhooks/callbacks (and an admin tool) change subscription state. App code only reads entitlements.
4. **Tenant first.** Subscriptions belong to the organization (tenant), not the individual user, unless the product is single-user.
5. **Fail closed for paid features, open for core ones.** If the entitlement check errors, deny premium features but keep login, billing and data export working.

## Data model (Supabase)

```sql
-- What can be sold
create table features (
  key text primary key,            -- 'reports.export', 'ai.assistant', 'users.seats'
  name text not null,
  kind text not null check (kind in ('boolean','limit','metered'))
);

create table plans (
  id text primary key,             -- 'free', 'basic', 'pro', 'enterprise'
  name text not null,
  price_kes integer not null,
  interval text not null check (interval in ('month','year')),
  is_public boolean default true
);

-- Which plan grants which feature, and how much
create table plan_features (
  plan_id text references plans(id),
  feature_key text references features(key),
  limit_value integer,             -- null = unlimited / boolean on
  primary key (plan_id, feature_key)
);

-- What each tenant has
create table subscriptions (
  id uuid primary key default gen_random_uuid(),
  org_id uuid not null references organizations(id),
  plan_id text not null references plans(id),
  status text not null check (status in ('trialing','active','past_due','canceled','expired')),
  current_period_end timestamptz not null,
  provider text not null check (provider in ('mpesa','stripe','manual')),
  provider_ref text,               -- Ratiba standing-order id or Stripe subscription id
  updated_at timestamptz default now()
);

-- Per-feature add-ons bought on top of a plan
create table addons (
  org_id uuid references organizations(id),
  feature_key text references features(key),
  limit_value integer,
  expires_at timestamptz,
  primary key (org_id, feature_key)
);

-- Metered usage
create table usage_counters (
  org_id uuid references organizations(id),
  feature_key text references features(key),
  period_start date not null,
  used integer not null default 0,
  primary key (org_id, feature_key, period_start)
);
```

Create one function the whole app uses:

```sql
create or replace function has_feature(p_org uuid, p_feature text)
returns boolean language sql stable security definer as $$
  select exists (
    select 1 from subscriptions s
    join plan_features pf on pf.plan_id = s.plan_id
    where s.org_id = p_org and pf.feature_key = p_feature
      and s.status in ('trialing','active')
      and s.current_period_end > now()
  ) or exists (
    select 1 from addons a
    where a.org_id = p_org and a.feature_key = p_feature
      and (a.expires_at is null or a.expires_at > now())
  );
$$;
```

Use it in RLS on premium tables, e.g. `using (is_member(org_id) and has_feature(org_id, 'reports.export'))`. Add a matching `remaining_quota(org, feature)` for limit and metered features, and increment `usage_counters` atomically inside the same transaction as the action.

## Frontend

- Load entitlements once per session into context: `useEntitlements()` returns `{ can(key), remaining(key), plan }`.
- Wrap premium UI in `<Gate feature="reports.export" fallback={<UpgradePrompt feature="reports.export" />}>`.
- Show locked features with an upgrade path instead of hiding them; that is how customers discover what higher tiers give.
- Refresh entitlements after any payment callback (Supabase Realtime on `subscriptions`).

## Billing integration

**M-Pesa (Kenya):** use the M-Pesa Daraja Agent Kit skills (daraja-recurring-billing for Ratiba, daraja-stk-push, daraja-callbacks).
- Subscription start: STK Push for the first period, then a Ratiba standing order for renewals.
- Daraja callback Edge Function: verify, make it idempotent on `TransactionID`, then extend `current_period_end` and set `status = 'active'`.
- Failed or missing renewal: `past_due` with a grace period (default 3 days), then `expired`.

**Stripe:** use the stripe-best-practices skill. Map `customer.subscription.updated/deleted` and `invoice.paid/payment_failed` webhooks onto the same `subscriptions` row.

Both providers must end in the same table and statuses, so the app never cares how the customer paid.

## Lifecycle rules

| Event | Action |
| --- | --- |
| Upgrade | Grant new features immediately; charge prorated difference or start the new plan now |
| Downgrade | Apply at period end; warn about features and data over the new limits |
| Payment fails | `past_due`, grace period, banner + SMS/email reminder |
| Grace ends | `expired`: premium features locked, data kept read-only, export still allowed |
| Cancel | Keep access until `current_period_end` |
| Over a limit | Block the new action, never delete existing data |

## Build order

1. Define feature keys and the plan matrix with the user (a table: plans as columns, features as rows).
2. Migrations for the tables above + `has_feature` + `remaining_quota` + seed data.
3. RLS policies on every premium table; Edge Function guards on every premium action.
4. Frontend `useEntitlements`, `<Gate>`, upgrade prompts, pricing page from the `plans` table.
5. Billing callbacks (M-Pesa and/or Stripe) writing `subscriptions`.
6. Lifecycle jobs: scheduled function for grace and expiry.
7. Admin screen: change a tenant's plan, grant add-ons, view usage.

## Tests (required before done)

- A free tenant calling a pro API directly gets 403, not just a hidden button.
- Two tenants cannot read each other's subscriptions or usage.
- Replaying the same M-Pesa callback does not extend the period twice.
- Expired tenants can still log in, pay and export their data.
- Usage counter cannot exceed the limit under concurrent requests.

## Output checklist

When finishing, report: the plan × feature matrix, migrations added, every endpoint/table now gated, billing events handled, and test results.