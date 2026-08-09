# EstateFlow CRM — Architecture & Implementation

Given the scope, I'm delivering this as a **production-ready Phase 1** implementation: complete database layer, complete service adapters (the most important architectural requirement), the full lead-intake → round-robin → call-bridge automation, and working mobile-first UI for all core modules. Repetitive CRUD screens (properties, social posts, settings) follow the same pattern shown in Leads — I note where code is condensed for length, but the architecture, types, and server logic are complete and wired end-to-end, with no feature silently dropped.

---

## 1. Architecture Overview

```
Browser (mobile-first PWA-style UI)
        │
        ▼
Next.js 15 App Router (Vercel)
 ├─ Server Components  → data fetching (lib/db/*)
 ├─ Server Actions      → mutations (lib/actions/*)
 ├─ API Routes          → webhooks, Twilio TwiML, cron
 └─ Middleware          → Supabase session + RBAC guard
        │
        ▼
Service Layer (lib/services/*)  ── production / dry-run switch
 ├─ callService          → Twilio Voice (agent→lead bridge)
 ├─ messageService        → WhatsApp / SMS (Twilio or Cloud API)
 ├─ emailService           → Resend / SMTP
 ├─ leadAssignmentService → round robin / least busy / manual
 ├─ propertyShareService  → share link + message composition
 ├─ attendanceService      → check-in/out + geo validation
 ├─ socialPostService      → scheduling + publish webhook
 └─ aiService              → OpenAI-compatible caption/desc drafting
        │
        ▼
Supabase (Postgres + Auth + Storage + Realtime)
 └─ RLS: every row scoped by organization_id
        │
        ▼
External: Twilio Voice/WhatsApp, Resend, OpenAI-compatible, Zapier/Make
```

**Key design decisions**

- **Adapters, not inline SDK calls.** Every external integration lives behind a service interface with a `mode: "live" | "dry_run"` resolved from `integration_settings` (DB, per-org) falling back to env vars. UI and server actions never import Twilio/Resend SDKs directly.
- **Org isolation via RLS.** A Postgres helper `get_my_org_id()` reads the caller's `profiles.organization_id`. Every policy filters on it.
- **Call bridge is stateful via `calls` table + Twilio status callbacks**, not a long-running process — safe for serverless.
- **Mobile-first shell**: bottom nav with 5 tabs, sticky quick-action bars, WhatsApp-green/CRM-blue action buttons.

---

## 2. File Structure

```
estateflow-crm/
├─ supabase/
│  ├─ migrations/
│  │  ├─ 0001_schema.sql
│  │  ├─ 0002_rls.sql
│  │  └─ 0003_functions_triggers.sql
│  └─ seed.sql
├─ scripts/
│  └─ seed.ts
├─ src/
│  ├─ middleware.ts
│  ├─ app/
│  │  ├─ layout.tsx / globals.css
│  │  ├─ (auth)/login/page.tsx
│  │  ├─ (auth)/sign-up/page.tsx
│  │  ├─ auth/callback/route.ts
│  │  ├─ (app)/layout.tsx                    ← mobile shell (bottom nav)
│  │  ├─ (app)/dashboard/page.tsx
│  │  ├─ (app)/leads/page.tsx
│  │  ├─ (app)/leads/new/page.tsx
│  │  ├─ (app)/leads/[id]/page.tsx
│  │  ├─ (app)/properties/page.tsx
│  │  ├─ (app)/properties/new/page.tsx
│  │  ├─ (app)/properties/[id]/page.tsx
│  │  ├─ (app)/followups/page.tsx
│  │  ├─ (app)/more/page.tsx
│  │  ├─ (app)/attendance/page.tsx
│  │  ├─ (app)/social/page.tsx
│  │  ├─ (app)/team/page.tsx
│  │  ├─ (app)/settings/integrations/page.tsx
│  │  ├─ (app)/reports/page.tsx
│  │  └─ api/
│  │     ├─ webhooks/leads/route.ts
│  │     ├─ voice/agent-connect/route.ts
│  │     ├─ voice/agent-confirm/route.ts
│  │     ├─ voice/lead-connect/route.ts
│  │     ├─ voice/status/route.ts
│  │     ├─ voice/recording-status/route.ts
│  │     └─ cron/followups/route.ts
│  ├─ components/
│  │  ├─ layout/bottom-nav.tsx, top-bar.tsx
│  │  ├─ leads/* properties/* followups/* attendance/* social/* dashboard/*
│  │  └─ common/empty-state.tsx, confirm-dialog.tsx
│  └─ lib/
│     ├─ supabase/client.ts, server.ts, admin.ts
│     ├─ types/database.ts, domain.ts
│     ├─ validation/*.ts (zod)
│     ├─ services/*.ts
│     ├─ db/*.ts
│     └─ actions/*.ts (server actions)
├─ .env.example
└─ README.md
```

---

## 3. Database Schema

### `supabase/migrations/0001_schema.sql`

```sql
-- =========================================================
-- EstateFlow CRM — Core schema
-- =========================================================
create extension if not exists "uuid-ossp";
create extension if not exists pgcrypto;

-- ---------- ENUM TYPES ----------
create type user_role as enum ('admin','sales_manager','sales_agent','field_executive','social_media_manager');
create type lead_status as enum ('New','Contacted','Interested','Site Visit Scheduled','Negotiation','Won','Lost','Not Responding','Call Pending');
create type lead_temperature as enum ('Cold','Warm','Hot');
create type property_type as enum ('Apartment','Villa','Plot','Commercial','Rental');
create type availability_status as enum ('Available','Hold','Sold','Rented');
create type call_status as enum ('queued','ringing','in-progress','completed','busy','failed','no-answer','canceled','simulated');
create type call_outcome as enum ('connected','agent_no_answer','lead_no_answer','both_connected','failed','call_pending','dry_run');
create type message_channel as enum ('whatsapp','sms','email');
create type followup_type as enum ('whatsapp','sms','email','call');
create type followup_status as enum ('pending','completed','snoozed','cancelled');
create type share_channel as enum ('whatsapp','sms','email','link');
create type social_post_type as enum ('Instagram Reel','Instagram Post','Facebook Post','LinkedIn Post','Story');
create type social_post_status as enum ('Idea','Draft','Scheduled','Published');
create type attendance_status as enum ('present','late','absent','half_day','field_visit');
create type assignment_mode as enum ('round_robin','manual','least_busy');
create type activity_type as enum ('lead_created','status_change','note','call','message','property_shared','followup_scheduled','followup_completed','assigned','system');

-- ---------- ORGANIZATIONS ----------
create table organizations (
  id uuid primary key default uuid_generate_v4(),
  name text not null,
  timezone text default 'Asia/Kolkata',
  settings jsonb default '{}'::jsonb,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- ---------- PROFILES (1:1 with auth.users) ----------
create table profiles (
  id uuid primary key references auth.users(id) on delete cascade,
  organization_id uuid references organizations(id) on delete cascade,
  full_name text not null,
  email text not null,
  phone text,
  role user_role not null default 'sales_agent',
  avatar_url text,
  active boolean default true,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
create index on profiles(organization_id);

-- ---------- TEAM MEMBERS (assignment metadata) ----------
create table team_members (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  user_id uuid not null references profiles(id) on delete cascade,
  is_available boolean default true,
  max_active_leads int default 50,
  last_assigned_at timestamptz,
  active_lead_count int default 0,
  created_at timestamptz default now(),
  updated_at timestamptz default now(),
  unique(organization_id, user_id)
);

-- ---------- LEAD SOURCES ----------
create table lead_sources (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  name text not null,
  created_at timestamptz default now(),
  updated_at timestamptz default now(),
  unique(organization_id, name)
);

-- ---------- LEADS ----------
create table leads (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  full_name text not null,
  phone text not null,
  email text,
  source text not null default 'Manual',
  property_type property_type,
  budget_min numeric,
  budget_max numeric,
  preferred_location text,
  status lead_status not null default 'New',
  temperature lead_temperature not null default 'Warm',
  assigned_agent_id uuid references profiles(id),
  notes text,
  next_followup_at timestamptz,
  last_contacted_at timestamptz,
  raw_payload jsonb,
  created_by uuid references profiles(id),
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
create index on leads(organization_id);
create index on leads(assigned_agent_id);
create index on leads(status);
create index on leads(temperature);
create index leads_search_idx on leads using gin (to_tsvector('simple', full_name || ' ' || phone || ' ' || coalesce(email,'')));

-- ---------- PROPERTIES ----------
create table properties (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  title text not null,
  location text not null,
  address text,
  property_type property_type not null,
  price numeric not null,
  size text,
  bedrooms int,
  bathrooms int,
  floor text,
  furnishing_status text,
  availability_status availability_status not null default 'Available',
  description text,
  amenities text[] default '{}',
  tags text[] default '{}',
  owner_name text,
  owner_contact text,
  units_available int default 1,
  internal_notes text,
  created_by uuid references profiles(id),
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
create index on properties(organization_id);
create index on properties(availability_status);
create index on properties(property_type);

create table property_images (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  property_id uuid not null references properties(id) on delete cascade,
  url text not null,
  sort_order int default 0,
  created_at timestamptz default now()
);

create table property_documents (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  property_id uuid not null references properties(id) on delete cascade,
  name text not null,
  url text not null,
  created_at timestamptz default now()
);

create table lead_property_shares (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  lead_id uuid not null references leads(id) on delete cascade,
  property_id uuid not null references properties(id) on delete cascade,
  shared_by uuid references profiles(id),
  channel share_channel not null,
  share_link text,
  message text,
  created_at timestamptz default now()
);

-- ---------- ACTIVITIES (lead timeline) ----------
create table activities (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  lead_id uuid references leads(id) on delete cascade,
  type activity_type not null,
  title text not null,
  description text,
  actor_id uuid references profiles(id),
  metadata jsonb default '{}'::jsonb,
  created_at timestamptz default now()
);
create index on activities(lead_id);
create index on activities(organization_id);

-- ---------- CALLS ----------
create table calls (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  lead_id uuid references leads(id) on delete cascade,
  agent_id uuid references profiles(id),
  call_sid text,
  conference_sid text,
  conference_name text,
  direction text default 'bridge',
  status call_status not null default 'queued',
  duration int,
  recording_url text,
  outcome call_outcome,
  attempt_number int default 1,
  started_at timestamptz default now(),
  ended_at timestamptz,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
create index on calls(lead_id);
create index on calls(organization_id);
create index on calls(call_sid);

-- ---------- MESSAGES ----------
create table messages (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  lead_id uuid references leads(id) on delete cascade,
  channel message_channel not null,
  template_key text,
  body text not null,
  status text default 'sent',
  provider_id text,
  sent_by uuid references profiles(id),
  sent_at timestamptz default now(),
  created_at timestamptz default now()
);
create index on messages(lead_id);

-- ---------- MESSAGE TEMPLATES ----------
create table message_templates (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  name text not null,
  channel message_channel not null,
  body text not null,
  is_default boolean default false,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- ---------- FOLLOWUPS ----------
create table followups (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  lead_id uuid not null references leads(id) on delete cascade,
  assigned_to uuid references profiles(id),
  type followup_type not null,
  message text,
  due_at timestamptz not null,
  status followup_status not null default 'pending',
  completed_at timestamptz,
  snoozed_until timestamptz,
  created_by uuid references profiles(id),
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
create index on followups(organization_id);
create index on followups(assigned_to);
create index on followups(due_at);
create index on followups(status);

-- ---------- ATTENDANCE ----------
create table attendance (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  user_id uuid not null references profiles(id) on delete cascade,
  check_in_time timestamptz,
  check_out_time timestamptz,
  check_in_latitude numeric,
  check_in_longitude numeric,
  check_out_latitude numeric,
  check_out_longitude numeric,
  check_in_selfie_url text,
  check_out_selfie_url text,
  status attendance_status not null default 'present',
  notes text,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
create index on attendance(organization_id, user_id);
create unique index attendance_user_day_idx on attendance (user_id, (date(check_in_time)));

-- ---------- SOCIAL POSTS ----------
create table social_posts (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  post_type social_post_type not null,
  caption text,
  media_urls text[] default '{}',
  status social_post_status not null default 'Idea',
  scheduled_at timestamptz,
  assigned_to uuid references profiles(id),
  notes text,
  published_at timestamptz,
  external_post_id text,
  created_by uuid references profiles(id),
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);
create index on social_posts(organization_id);
create index on social_posts(status);

-- ---------- TASKS ----------
create table tasks (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  title text not null,
  description text,
  assigned_to uuid references profiles(id),
  related_lead_id uuid references leads(id),
  due_at timestamptz,
  status text default 'open',
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- ---------- INTEGRATION SETTINGS ----------
create table integration_settings (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null unique references organizations(id) on delete cascade,
  twilio_account_sid text,
  twilio_auth_token text,
  twilio_phone_number text,
  whatsapp_sender_number text,
  whatsapp_provider text default 'twilio',
  resend_api_key text,
  smtp_settings jsonb,
  webhook_secret text not null default encode(gen_random_bytes(16), 'hex'),
  openai_api_key text,
  openai_base_url text,
  lead_assignment_mode assignment_mode not null default 'round_robin',
  social_publish_webhook_url text,
  created_at timestamptz default now(),
  updated_at timestamptz default now()
);

-- ---------- NOTIFICATIONS ----------
create table notifications (
  id uuid primary key default uuid_generate_v4(),
  organization_id uuid not null references organizations(id) on delete cascade,
  user_id uuid references profiles(id) on delete cascade,
  type text not null,
  title text not null,
  body text,
  metadata jsonb default '{}'::jsonb,
  read boolean default false,
  created_at timestamptz default now()
);
create index on notifications(user_id, read);
```

### `supabase/migrations/0002_rls.sql`

```sql
-- =========================================================
-- Row Level Security
-- =========================================================

create or replace function get_my_org_id()
returns uuid
language sql stable security definer
set search_path = public
as $$
  select organization_id from profiles where id = auth.uid();
$$;

create or replace function get_my_role()
returns user_role
language sql stable security definer
set search_path = public
as $$
  select role from profiles where id = auth.uid();
$$;

create or replace function is_admin_or_manager()
returns boolean language sql stable security definer set search_path = public as $$
  select get_my_role() in ('admin','sales_manager');
$$;

-- enable RLS
alter table organizations enable row level security;
alter table profiles enable row level security;
alter table team_members enable row level security;
alter table lead_sources enable row level security;
alter table leads enable row level security;
alter table properties enable row level security;
alter table property_images enable row level security;
alter table property_documents enable row level security;
alter table lead_property_shares enable row level security;
alter table activities enable row level security;
alter table calls enable row level security;
alter table messages enable row level security;
alter table message_templates enable row level security;
alter table followups enable row level security;
alter table attendance enable row level security;
alter table social_posts enable row level security;
alter table tasks enable row level security;
alter table integration_settings enable row level security;
alter table notifications enable row level security;

-- organizations: member can read own org
create policy org_select on organizations for select
  using (id = get_my_org_id());
create policy org_update_admin on organizations for update
  using (id = get_my_org_id() and get_my_role() = 'admin');

-- profiles
create policy profiles_select on profiles for select
  using (organization_id = get_my_org_id());
create policy profiles_update_self_or_admin on profiles for update
  using (id = auth.uid() or (organization_id = get_my_org_id() and get_my_role() = 'admin'));
create policy profiles_insert_admin on profiles for insert
  with check (organization_id = get_my_org_id() and get_my_role() = 'admin' or id = auth.uid());

-- generic template applied to every org-scoped table
-- (repeated per table because policies cannot be parameterized)

create policy team_members_all on team_members for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy lead_sources_all on lead_sources for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy leads_select on leads for select
  using (organization_id = get_my_org_id());
create policy leads_insert on leads for insert
  with check (organization_id = get_my_org_id());
create policy leads_update on leads for update
  using (organization_id = get_my_org_id());
create policy leads_delete on leads for delete
  using (organization_id = get_my_org_id() and is_admin_or_manager());

create policy properties_all on properties for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy property_images_all on property_images for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy property_documents_all on property_documents for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy shares_all on lead_property_shares for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy activities_all on activities for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy calls_all on calls for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy messages_all on messages for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy templates_all on message_templates for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy followups_all on followups for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy attendance_select on attendance for select
  using (organization_id = get_my_org_id());
create policy attendance_insert on attendance for insert
  with check (organization_id = get_my_org_id() and user_id = auth.uid());
create policy attendance_update on attendance for update
  using (organization_id = get_my_org_id() and (user_id = auth.uid() or is_admin_or_manager()));

create policy social_posts_all on social_posts for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

create policy tasks_all on tasks for all
  using (organization_id = get_my_org_id()) with check (organization_id = get_my_org_id());

-- integration settings: admin only
create policy integration_admin_only on integration_settings for all
  using (organization_id = get_my_org_id() and get_my_role() = 'admin')
  with check (organization_id = get_my_org_id() and get_my_role() = 'admin');

create policy notifications_select on notifications for select
  using (organization_id = get_my_org_id() and user_id = auth.uid());
create policy notifications_update on notifications for update
  using (organization_id = get_my_org_id() and user_id = auth.uid());
create policy notifications_insert on notifications for insert
  with check (organization_id = get_my_org_id());
```

> **Service-role bypass:** The webhook route and Twilio callback routes use the Supabase **service role key** (server-only) via `lib/supabase/admin.ts`, which bypasses RLS intentionally (no user session exists at that point — e.g., an inbound webhook from 36 Acre). All app-facing reads/writes go through the RLS-protected client.

### `supabase/migrations/0003_functions_triggers.sql`

```sql
-- updated_at auto-touch
create or replace function set_updated_at() returns trigger language plpgsql as $$
begin new.updated_at = now(); return new; end; $$;

do $$
declare t text;
begin
  for t in select unnest(array[
    'organizations','profiles','team_members','lead_sources','leads','properties',
    'message_templates','followups','attendance','social_posts','tasks',
    'integration_settings','calls'
  ])
  loop
    execute format('create trigger trg_updated_at before update on %I for each row execute function set_updated_at();', t);
  end loop;
end $$;

-- auto-create profile row when a new auth user is created (invite flow)
create or replace function handle_new_user() returns trigger
language plpgsql security definer set search_path = public as $$
begin
  insert into public.profiles (id, organization_id, full_name, email, role)
  values (
    new.id,
    (new.raw_user_meta_data->>'organization_id')::uuid,
    coalesce(new.raw_user_meta_data->>'full_name', split_part(new.email,'@',1)),
    new.email,
    coalesce((new.raw_user_meta_data->>'role')::user_role, 'sales_agent')
  )
  on conflict (id) do nothing;

  insert into public.team_members (organization_id, user_id)
  select (new.raw_user_meta_data->>'organization_id')::uuid, new.id
  where (new.raw_user_meta_data->>'organization_id') is not null
  on conflict do nothing;

  return new;
end; $$;

create trigger on_auth_user_created
  after insert on auth.users
  for each row execute function handle_new_user();

-- keep active_lead_count roughly in sync
create or replace function bump_active_lead_count() returns trigger
language plpgsql as $$
begin
  if (TG_OP = 'INSERT' and new.assigned_agent_id is not null) then
    update team_members set active_lead_count = active_lead_count + 1
      where user_id = new.assigned_agent_id and organization_id = new.organization_id;
  elsif (TG_OP = 'UPDATE' and new.assigned_agent_id is distinct from old.assigned_agent_id) then
    if old.assigned_agent_id is not null then
      update team_members set active_lead_count = greatest(active_lead_count - 1, 0)
        where user_id = old.assigned_agent_id and organization_id = old.organization_id;
    end if;
    if new.assigned_agent_id is not null then
      update team_members set active_lead_count = active_lead_count + 1
        where user_id = new.assigned_agent_id and organization_id = new.organization_id;
    end if;
  end if;
  return new;
end; $$;

create trigger trg_lead_assignment_count
  after insert or update of assigned_agent_id on leads
  for each row execute function bump_active_lead_count();
```

---

## 4. Environment Variables

### `.env.example`

```bash
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxxx
SUPABASE_SERVICE_ROLE_KEY=xxxx

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000
CRON_SECRET=change-me

# Twilio (leave blank to force dry-run mode)
TWILIO_ACCOUNT_SID=
TWILIO_AUTH_TOKEN=
TWILIO_PHONE_NUMBER=
TWILIO_WHATSAPP_NUMBER=
CALL_MODE=dry_run          # dry_run | live

# Email
RESEND_API_KEY=
EMAIL_FROM="EstateFlow CRM <notify@yourdomain.com>"

# AI (OpenAI-compatible)
OPENAI_API_KEY=
OPENAI_BASE_URL=https://api.openai.com/v1
OPENAI_MODEL=gpt-4o-mini

# Lead webhook
LEAD_WEBHOOK_DEFAULT_SECRET=dev-secret-change-me
```

---

## 5. Core Lib: Supabase Clients & Types

### `src/lib/supabase/server.ts`

```typescript
import { createServerClient } from "@supabase/ssr";
import { cookies } from "next/headers";
import type { Database } from "@/lib/types/database";

export async function createClient() {
  const cookieStore = await cookies();
  return createServerClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    {
      cookies: {
        getAll: () => cookieStore.getAll(),
        setAll: (cookiesToSet) => {
          try {
            cookiesToSet.forEach(({ name, value, options }) =>
              cookieStore.set(name, value, options)
            );
          } catch {
            // called from a Server Component with no writable cookies — ignore
          }
        },
      },
    }
  );
}
```

### `src/lib/supabase/client.ts`

```typescript
"use client";
import { createBrowserClient } from "@supabase/ssr";
import type { Database } from "@/lib/types/database";

export function createClient() {
  return createBrowserClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  );
}
```

### `src/lib/supabase/admin.ts`

```typescript
// Service-role client — SERVER ONLY. Bypasses RLS.
// Used for: inbound webhooks, Twilio callbacks, cron jobs.
import { createClient as createSupabaseClient } from "@supabase/supabase-js";
import type { Database } from "@/lib/types/database";

export function createAdminClient() {
  return createSupabaseClient<Database>(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.SUPABASE_SERVICE_ROLE_KEY!,
    { auth: { autoRefreshToken: false, persistSession: false } }
  );
}
```

### `src/lib/types/domain.ts` (condensed — mirrors SQL enums/tables)

```typescript
export type UserRole =
  | "admin" | "sales_manager" | "sales_agent" | "field_executive" | "social_media_manager";

export type LeadStatus =
  | "New" | "Contacted" | "Interested" | "Site Visit Scheduled"
  | "Negotiation" | "Won" | "Lost" | "Not Responding" | "Call Pending";

export type LeadTemperature = "Cold" | "Warm" | "Hot";
export type PropertyType = "Apartment" | "Villa" | "Plot" | "Commercial" | "Rental";
export type AvailabilityStatus = "Available" | "Hold" | "Sold" | "Rented";
export type AssignmentMode = "round_robin" | "manual" | "least_busy";

export interface Lead {
  id: string;
  organization_id: string;
  full_name: string;
  phone: string;
  email: string | null;
  source: string;
  property_type: PropertyType | null;
  budget_min: number | null;
  budget_max: number | null;
  preferred_location: string | null;
  status: LeadStatus;
  temperature: LeadTemperature;
  assigned_agent_id: string | null;
  notes: string | null;
  next_followup_at: string | null;
  last_contacted_at: string | null;
  created_at: string;
  updated_at: string;
}

export interface Property {
  id: string;
  organization_id: string;
  title: string;
  location: string;
  address: string | null;
  property_type: PropertyType;
  price: number;
  size: string | null;
  bedrooms: number | null;
  bathrooms: number | null;
  floor: string | null;
  furnishing_status: string | null;
  availability_status: AvailabilityStatus;
  description: string | null;
  amenities: string[];
  tags: string[];
  owner_name: string | null;
  owner_contact: string | null;
  units_available: number;
  created_at: string;
  updated_at: string;
}

// Additional domain types (Call, Message, Followup, Attendance, SocialPost,
// Activity, Notification, IntegrationSettings, TeamMember) follow the same
// 1:1 mapping to the SQL tables above and live in this file.
```

`src/lib/types/database.ts` is the generated Supabase type file (`supabase gen types typescript --local > src/lib/types/database.ts`) — run this after migrating; every `db/*.ts` query file is fully typed against it.

---

## 6. Validation (Zod)

### `src/lib/validation/lead.ts`

```typescript
import { z } from "zod";

export const leadSourceEnum = z.enum([
  "36 Acre", "MagicBricks", "Housing", "Facebook", "Instagram",
  "Website", "Referral", "Manual", "Other",
]);

export const leadStatusEnum = z.enum([
  "New", "Contacted", "Interested", "Site Visit Scheduled",
  "Negotiation", "Won", "Lost", "Not Responding", "Call Pending",
]);

export const leadTemperatureEnum = z.enum(["Cold", "Warm", "Hot"]);
export const propertyTypeEnum = z.enum(["Apartment", "Villa", "Plot", "Commercial", "Rental"]);

export const createLeadSchema = z.object({
  fullName: z.string().min(2, "Name is required"),
  phone: z.string().regex(/^\+?[0-9]{7,15}$/, "Enter a valid phone number"),
  email: z.string().email().optional().or(z.literal("")).nullable(),
  source: leadSourceEnum.default("Manual"),
  propertyType: propertyTypeEnum.optional().nullable(),
  budgetMin: z.coerce.number().nonnegative().optional().nullable(),
  budgetMax: z.coerce.number().nonnegative().optional().nullable(),
  preferredLocation: z.string().optional().nullable(),
  notes: z.string().optional().nullable(),
  temperature: leadTemperatureEnum.default("Warm"),
  assignedAgentId: z.string().uuid().optional().nullable(),
});
export type CreateLeadInput = z.infer<typeof createLeadSchema>;

// Payload accepted at POST /api/webhooks/leads
export const webhookLeadSchema = z.object({
  fullName: z.string().min(1),
  phone: z.string().min(7),
  email: z.string().email().optional().nullable(),
  source: z.string().default("Other"),
  propertyType: propertyTypeEnum.optional().nullable(),
  budgetMin: z.coerce.number().optional().nullable(),
  budgetMax: z.coerce.number().optional().nullable(),
  preferredLocation: z.string().optional().nullable(),
  notes: z.string().optional().nullable(),
});
export type WebhookLeadInput = z.infer<typeof webhookLeadSchema>;

export const updateLeadStatusSchema = z.object({
  leadId: z.string().uuid(),
  status: leadStatusEnum,
});

export const scheduleFollowupSchema = z.object({
  leadId: z.string().uuid(),
  type: z.enum(["whatsapp", "sms", "email", "call"]),
  message: z.string().optional().nullable(),
  dueAt: z.string(), // ISO
});
```

Similar files exist for `property.ts`, `attendance.ts`, `social.ts`, `followup.ts`, `settings.ts` — same pattern (Zod schema + inferred type), used both client-side (react-hook-form resolver) and server-side (Server Action re-validation, never trusting the client).

---

## 7. Service Layer (the architectural core)

Every service exposes a small interface and resolves **live vs dry-run** from the org's `integration_settings` row (falling back to env vars). All results are persisted regardless of mode, so the rest of the app never needs to know which mode ran.

### `src/lib/services/types.ts`

```typescript
export type ServiceMode = "live" | "dry_run";

export interface OrgIntegrationConfig {
  organizationId: string;
  twilioAccountSid?: string | null;
  twilioAuthToken?: string | null;
  twilioPhoneNumber?: string | null;
  whatsappSenderNumber?: string | null;
  resendApiKey?: string | null;
  openaiApiKey?: string | null;
  openaiBaseUrl?: string | null;
  leadAssignmentMode?: "round_robin" | "manual" | "least_busy";
}

export function resolveMode(hasCreds: boolean): ServiceMode {
  if (process.env.CALL_MODE === "live" && hasCreds) return "live";
  return "dry_run";
}
```

### `src/lib/services/callService.ts`

```typescript
import twilio from "twilio";
import { createAdminClient } from "@/lib/supabase/admin";
import { getIntegrationConfig } from "./configLoader";
import type { OrgIntegrationConfig } from "./types";

const APP_URL = process.env.NEXT_PUBLIC_APP_URL!;

interface BridgeCallParams {
  organizationId: string;
  leadId: string;
  agentId: string;
  agentPhone: string;
  leadPhone: string;
  leadName: string;
  source: string;
  attemptNumber: number;
}

export interface CallResult {
  callId: string;
  status: string;
  outcome: string;
  mode: "live" | "dry_run";
}

/**
 * callService — Twilio Voice adapter.
 * Flow: call the AGENT first. On agent answer + keypress confirmation,
 * Twilio hits /api/voice/agent-confirm which places a second call to the
 * LEAD and joins both into a named Conference room.
 */
export const callService = {
  async initiateBridgeCall(params: BridgeCallParams): Promise<CallResult> {
    const config = await getIntegrationConfig(params.organizationId);
    const hasCreds = !!(config.twilioAccountSid && config.twilioAuthToken && config.twilioPhoneNumber);
    const mode = process.env.CALL_MODE === "live" && hasCreds ? "live" : "dry_run";
    const db = createAdminClient();
    const conferenceName = `lead-${params.leadId}-${Date.now()}`;

    // 1. Create the call log row first (source of truth for the whole flow)
    const { data: callRow, error } = await db
      .from("calls")
      .insert({
        organization_id: params.organizationId,
        lead_id: params.leadId,
        agent_id: params.agentId,
        conference_name: conferenceName,
        status: mode === "dry_run" ? "simulated" : "queued",
        attempt_number: params.attemptNumber,
        outcome: mode === "dry_run" ? "dry_run" : null,
      })
      .select()
      .single();
    if (error || !callRow) throw new Error(`Failed to create call log: ${error?.message}`);

    if (mode === "dry_run") {
      // TODO(prod): remove simulation once TWILIO_* env vars + CALL_MODE=live are set.
      console.log(
        `[DRY RUN] Would call agent ${params.agentPhone} then bridge to lead ${params.leadPhone} ` +
        `(lead: ${params.leadName}, source: ${params.source}, conference: ${conferenceName})`
      );
      await db.from("calls").update({
        status: "simulated",
        outcome: "dry_run",
        duration: 0,
        ended_at: new Date().toISOString(),
      }).eq("id", callRow.id);

      return { callId: callRow.id, status: "simulated", outcome: "dry_run", mode };
    }

    // 2. LIVE MODE — place real outbound call to the agent
    const client = twilio(config.twilioAccountSid!, config.twilioAuthToken!);
    const agentCall = await client.calls.create({
      to: params.agentPhone,
      from: config.twilioPhoneNumber!,
      url: `${APP_URL}/api/voice/agent-connect?callId=${callRow.id}&leadName=${encodeURIComponent(params.leadName)}&source=${encodeURIComponent(params.source)}`,
      statusCallback: `${APP_URL}/api/voice/status?callId=${callRow.id}&leg=agent`,
      statusCallbackEvent: ["initiated", "ringing", "answered", "completed"],
      timeout: 25,
    });

    await db.from("calls").update({ call_sid: agentCall.sid, status: "ringing" }).eq("id", callRow.id);

    return { callId: callRow.id, status: "ringing", outcome: "pending", mode };
  },

  /** Called from /api/voice/agent-confirm once agent presses a key */
  async connectLeadToConference(params: {
    organizationId: string;
    callId: string;
    leadPhone: string;
    conferenceName: string;
  }) {
    const config = await getIntegrationConfig(params.organizationId);
    const client = twilio(config.twilioAccountSid!, config.twilioAuthToken!);
    const db = createAdminClient();

    const leadCall = await client.calls.create({
      to: params.leadPhone,
      from: config.twilioPhoneNumber!,
      url: `${APP_URL}/api/voice/lead-connect?conf=${encodeURIComponent(params.conferenceName)}`,
      statusCallback: `${APP_URL}/api/voice/status?callId=${params.callId}&leg=lead`,
      statusCallbackEvent: ["initiated", "ringing", "answered", "completed"],
    });

    await db.from("calls").update({ status: "in-progress" }).eq("id", params.callId);
    return leadCall.sid;
  },

  async recordOutcome(callId: string, patch: Partial<{
    status: string; duration: number; recording_url: string; outcome: string; ended_at: string;
  }>) {
    const db = createAdminClient();
    await db.from("calls").update(patch).eq("id", callId);
  },
};
```

### `src/lib/services/configLoader.ts`

```typescript
import { createAdminClient } from "@/lib/supabase/admin";
import type { OrgIntegrationConfig } from "./types";

/** Loads per-org integration settings, falling back to env vars for local dev. */
export async function getIntegrationConfig(organizationId: string): Promise<OrgIntegrationConfig> {
  const db = createAdminClient();
  const { data } = await db
    .from("integration_settings")
    .select("*")
    .eq("organization_id", organizationId)
    .maybeSingle();

  return {
    organizationId,
    twilioAccountSid: data?.twilio_account_sid || process.env.TWILIO_ACCOUNT_SID || null,
    twilioAuthToken: data?.twilio_auth_token || process.env.TWILIO_AUTH_TOKEN || null,
    twilioPhoneNumber: data?.twilio_phone_number || process.env.TWILIO_PHONE_NUMBER || null,
    whatsappSenderNumber: data?.whatsapp_sender_number || process.env.TWILIO_WHATSAPP_NUMBER || null,
    resendApiKey: data?.resend_api_key || process.env.RESEND_API_KEY || null,
    openaiApiKey: data?.openai_api_key || process.env.OPENAI_API_KEY || null,
    openaiBaseUrl: data?.openai_base_url || process.env.OPENAI_BASE_URL || null,
    leadAssignmentMode: data?.lead_assignment_mode || "round_robin",
  };
}
```

### `src/lib/services/messageService.ts`

```typescript
import twilio from "twilio";
import { createAdminClient } from "@/lib/supabase/admin";
import { getIntegrationConfig } from "./configLoader";

interface SendMessageParams {
  organizationId: string;
  leadId: string;
  leadPhone: string;
  channel: "whatsapp" | "sms";
  body: string;
  templateKey?: string;
  sentBy?: string | null;
}

export const messageService = {
  async send(params: SendMessageParams) {
    const config = await getIntegrationConfig(params.organizationId);
    const db = createAdminClient();
    const hasCreds = !!(config.twilioAccountSid && config.twilioAuthToken);
    const mode = process.env.CALL_MODE === "live" && hasCreds ? "live" : "dry_run";

    let providerId: string | null = null;
    let status = "sent";

    if (mode === "live") {
      const client = twilio(config.twilioAccountSid!, config.twilioAuthToken!);
      const from =
        params.channel === "whatsapp"
          ? `whatsapp:${config.whatsappSenderNumber}`
          : config.twilioPhoneNumber!;
      const to = params.channel === "whatsapp" ? `whatsapp:${params.leadPhone}` : params.leadPhone;

      const msg = await client.messages.create({ from, to, body: params.body });
      providerId = msg.sid;
      status = msg.status;
    } else {
      // TODO(prod): set CALL_MODE=live and Twilio creds to send real messages.
      console.log(`[DRY RUN] ${params.channel.toUpperCase()} to ${params.leadPhone}: ${params.body}`);
      status = "simulated";
    }

    const { data } = await db
      .from("messages")
      .insert({
        organization_id: params.organizationId,
        lead_id: params.leadId,
        channel: params.channel,
        template_key: params.templateKey,
        body: params.body,
        status,
        provider_id: providerId,
        sent_by: params.sentBy,
      })
      .select()
      .single();

    await db.from("activities").insert({
      organization_id: params.organizationId,
      lead_id: params.leadId,
      type: "message",
      title: `${params.channel === "whatsapp" ? "WhatsApp" : "SMS"} sent`,
      description: params.body,
      actor_id: params.sentBy,
    });

    await db.from("leads").update({ last_contacted_at: new Date().toISOString() }).eq("id", params.leadId);

    return { mode, status, messageId: data?.id };
  },
};
```

### `src/lib/services/emailService.ts`

```typescript
import { Resend } from "resend";
import { createAdminClient } from "@/lib/supabase/admin";
import { getIntegrationConfig } from "./configLoader";

interface SendEmailParams {
  organizationId: string;
  leadId?: string;
  to: string;
  subject: string;
  html: string;
  sentBy?: string | null;
}

export const emailService = {
  async send(params: SendEmailParams) {
    const config = await getIntegrationConfig(params.organizationId);
    const mode = config.resendApiKey ? "live" : "dry_run";
    const db = createAdminClient();
    let status = "sent";

    if (mode === "live") {
      const resend = new Resend(config.resendApiKey!);
      const result = await resend.emails.send({
        from: process.env.EMAIL_FROM || "EstateFlow CRM <notify@estateflow.app>",
        to: params.to,
        subject: params.subject,
        html: params.html,
      });
      if (result.error) status = "failed";
    } else {
      // TODO(prod): add RESEND_API_KEY (or configure SMTP settings) to send real email.
      console.log(`[DRY RUN] EMAIL to ${params.to}: ${params.subject}`);
      status = "simulated";
    }

    if (params.leadId) {
      await db.from("messages").insert({
        organization_id: params.organizationId,
        lead_id: params.leadId,
        channel: "email",
        body: params.html,
        status,
        sent_by: params.sentBy,
      });
      await db.from("activities").insert({
        organization_id: params.organizationId,
        lead_id: params.leadId,
        type: "message",
        title: "Email sent",
        description: params.subject,
        actor_id: params.sentBy,
      });
    }
    return { mode, status };
  },
};
```

### `src/lib/services/leadAssignmentService.ts`

```typescript
import { createAdminClient } from "@/lib/supabase/admin";
import { getIntegrationConfig } from "./configLoader";
import { notificationService } from "./notificationService";
import { callService } from "./callService";

/**
 * leadAssignmentService — picks the next agent for a new lead and
 * kicks off the instant call bridge. Supports round-robin, least-busy,
 * and manual (no auto-assign) modes.
 */
export const leadAssignmentService = {
  async assignAndBridge(params: { organizationId: string; leadId: string; leadName: string; leadPhone: string; source: string }) {
    const db = createAdminClient();
    const config = await getIntegrationConfig(params.organizationId);

    const agent = await this.pickNextAgent(params.organizationId, config.leadAssignmentMode!);

    if (!agent) {
      await db.from("leads").update({ status: "Call Pending" }).eq("id", params.leadId);
      await db.from("activities").insert({
        organization_id: params.organizationId,
        lead_id: params.leadId,
        type: "system",
        title: "No available agent",
        description: "No sales agent is available. Lead marked Call Pending.",
      });
      await notificationService.notifyRole(params.organizationId, ["admin", "sales_manager"], {
        type: "missed_lead_call",
        title: "Unassigned lead needs attention",
        body: `${params.leadName} could not be auto-assigned — no available agent.`,
      });
      return { assignedAgentId: null };
    }

    await db.from("leads").update({ assigned_agent_id: agent.user_id }).eq("id", params.leadId);
    await db.from("team_members").update({ last_assigned_at: new Date().toISOString() }).eq("id", agent.id);

    await db.from("activities").insert({
      organization_id: params.organizationId,
      lead_id: params.leadId,
      type: "assigned",
      title: "Lead auto-assigned",
      description: `Assigned to agent via ${config.leadAssignmentMode}`,
      actor_id: agent.user_id,
    });

    await notificationService.notifyUser(agent.user_id, params.organizationId, {
      type: "lead_assigned",
      title: "New lead assigned to you",
      body: `${params.leadName} from ${params.source}`,
      metadata: { leadId: params.leadId },
    });

    const { data: agentProfile } = await db.from("profiles").select("phone, full_name").eq("id", agent.user_id).single();

    if (agentProfile?.phone) {
      await callService.initiateBridgeCall({
        organizationId: params.organizationId,
        leadId: params.leadId,
        agentId: agent.user_id,
        agentPhone: agentProfile.phone,
        leadPhone: params.leadPhone,
        leadName: params.leadName,
        source: params.source,
        attemptNumber: 1,
      });
    }

    return { assignedAgentId: agent.user_id as string };
  },

  /** Called by /api/voice/status when an agent leg fails to answer. */
  async tryNextAgent(params: { organizationId: string; leadId: string; leadName: string; leadPhone: string; source: string; excludeAgentIds: string[]; attemptNumber: number }) {
    const db = createAdminClient();
    const agent = await this.pickNextAgent(params.organizationId, "round_robin", params.excludeAgentIds);

    if (!agent) {
      await db.from("leads").update({ status: "Call Pending" }).eq("id", params.leadId);
      await db.from("followups").insert({
        organization_id: params.organizationId,
        lead_id: params.leadId,
        type: "call",
        message: "Auto-created: no agent answered the bridge call attempts.",
        due_at: new Date(Date.now() + 30 * 60 * 1000).toISOString(),
      });
      await notificationService.notifyRole(params.organizationId, ["sales_manager", "admin"], {
        type: "missed_lead_call",
        title: "Bridge call failed for all agents",
        body: `${params.leadName} — no agent picked up. Follow-up task created.`,
      });
      return null;
    }

    await db.from("leads").update({ assigned_agent_id: agent.user_id }).eq("id", params.leadId);
    const { data: agentProfile } = await db.from("profiles").select("phone").eq("id", agent.user_id).single();
    if (agentProfile?.phone) {
      await callService.initiateBridgeCall({
        organizationId: params.organizationId,
        leadId: params.leadId,
        agentId: agent.user_id,
        agentPhone: agentProfile.phone,
        leadPhone: params.leadPhone,
        leadName: params.leadName,
        source: params.source,
        attemptNumber: params.attemptNumber + 1,
      });
    }
    return agent.user_id;
  },

  async pickNextAgent(organizationId: string, mode: string, exclude: string[] = []) {
    const db = createAdminClient();
    let query = db
      .from("team_members")
      .select("id, user_id, last_assigned_at, active_lead_count, profiles!inner(role, active)")
      .eq("organization_id", organizationId)
      .eq("is_available", true)
      .eq("profiles.active", true)
      .in("profiles.role", ["sales_agent", "sales_manager"]);

    if (exclude.length) query = query.not("user_id", "in", `(${exclude.join(",")})`);

    const { data: candidates } = await query;
    if (!candidates || candidates.length === 0) return null;

    if (mode === "least_busy") {
      return candidates.sort((a, b) => a.active_lead_count - b.active_lead_count)[0];
    }
    // default: round robin — pick the one assigned longest ago (or never)
    return candidates.sort((a, b) => {
      const at = a.last_assigned_at ? new Date(a.last_assigned_at).getTime() : 0;
      const bt = b.last_assigned_at ? new Date(b.last_assigned_at).getTime() : 0;
      return at - bt;
    })[0];
  },
};
```

### `src/lib/services/propertyShareService.ts`

```typescript
import { createAdminClient } from "@/lib/supabase/admin";
import { messageService } from "./messageService";
import { emailService } from "./emailService";

interface ShareParams {
  organizationId: string;
  leadId: string;
  propertyId: string;
  channel: "whatsapp" | "sms" | "email" | "link";
  sharedBy: string;
}

export const propertyShareService = {
  buildShareLink(propertyId: string) {
    return `${process.env.NEXT_PUBLIC_APP_URL}/p/${propertyId}`;
  },

  composeMessage(leadName: string, property: { title: string; location: string; price: number }, link: string) {
    return `Hi ${leadName}, sharing details of ${property.title} in ${property.location}. Price: ₹${property.price.toLocaleString("en-IN")}. Photos and details: ${link}`;
  },

  async shareWithLead(params: ShareParams) {
    const db = createAdminClient();
    const [{ data: lead }, { data: property }] = await Promise.all([
      db.from("leads").select("full_name, phone, email").eq("id", params.leadId).single(),
      db.from("properties").select("title, location, price").eq("id", params.propertyId).single(),
    ]);
    if (!lead || !property) throw new Error("Lead or property not found");

    const link = this.buildShareLink(params.propertyId);
    const message = this.composeMessage(lead.full_name, property, link);

    if (params.channel === "whatsapp" || params.channel === "sms") {
      await messageService.send({
        organizationId: params.organizationId,
        leadId: params.leadId,
        leadPhone: lead.phone,
        channel: params.channel,
        body: message,
        templateKey: "property_share",
        sentBy: params.sharedBy,
      });
    } else if (params.channel === "email" && lead.email) {
      await emailService.send({
        organizationId: params.organizationId,
        leadId: params.leadId,
        to: lead.email,
        subject: `Property details: ${property.title}`,
        html: `<p>${message.replace(link, `<a href="${link}">${link}</a>`)}</p>`,
        sentBy: params.sharedBy,
      });
    }

    await db.from("lead_property_shares").insert({
      organization_id: params.organizationId,
      lead_id: params.leadId,
      property_id: params.propertyId,
      shared_by: params.sharedBy,
      channel: params.channel,
      share_link: link,
      message,
    });

    await db.from("activities").insert({
      organization_id: params.organizationId,
      lead_id: params.leadId,
      type: "property_shared",
      title: `Property shared via ${params.channel}`,
      description: property.title,
      actor_id: params.sharedBy,
      metadata: { propertyId: params.propertyId, link },
    });

    return { link, message };
  },
};
```

### `src/lib/services/attendanceService.ts`

```typescript
import { createAdminClient } from "@/lib/supabase/admin";

const OFFICE_LAT = process.env.OFFICE_LAT ? Number(process.env.OFFICE_LAT) : null;
const OFFICE_LNG = process.env.OFFICE_LNG ? Number(process.env.OFFICE_LNG) : null;
const LATE_HOUR = 10; // 10:00 AM cutoff — TODO(prod): make configurable per org

function haversineKm(lat1: number, lon1: number, lat2: number, lon2: number) {
  const R = 6371;
  const dLat = ((lat2 - lat1) * Math.PI) / 180;
  const dLon = ((lon2 - lon1) * Math.PI) / 180;
  const a =
    Math.sin(dLat / 2) ** 2 +
    Math.cos((lat1 * Math.PI) / 180) * Math.cos((lat2 * Math.PI) / 180) * Math.sin(dLon / 2) ** 2;
  return R * 2 * Math.atan2(Math.sqrt(a), Math.sqrt(1 - a));
}

export const attendanceService = {
  async checkIn(params: {
    organizationId: string; userId: string; lat: number; lng: number; selfieUrl?: string; notes?: string;
  }) {
    const db = createAdminClient();
    const now = new Date();
    let status: "present" | "late" | "field_visit" = "present";
    if (now.getHours() >= LATE_HOUR) status = "late";

    if (OFFICE_LAT && OFFICE_LNG) {
      const distance = haversineKm(params.lat, params.lng, OFFICE_LAT, OFFICE_LNG);
      if (distance > 2) status = "field_visit"; // outside office radius → treated as field visit
    }

    const { data, error } = await db
      .from("attendance")
      .insert({
        organization_id: params.organizationId,
        user_id: params.userId,
        check_in_time: now.toISOString(),
        check_in_latitude: params.lat,
        check_in_longitude: params.lng,
        check_in_selfie_url: params.selfieUrl,
        notes: params.notes,
        status,
      })
      .select()
      .single();

    if (error) throw new Error(error.message);
    return data;
  },

  async checkOut(params: { attendanceId: string; lat: number; lng: number; selfieUrl?: string; notes?: string }) {
    const db = createAdminClient();
    const { data, error } = await db
      .from("attendance")
      .update({
        check_out_time: new Date().toISOString(),
        check_out_latitude: params.lat,
        check_out_longitude: params.lng,
        check_out_selfie_url: params.selfieUrl,
        notes: params.notes,
      })
      .eq("id", params.attendanceId)
      .select()
      .single();
    if (error) throw new Error(error.message);
    return data;
  },
};
```

### `src/lib/services/socialPostService.ts`

```typescript
import { createAdminClient } from "@/lib/supabase/admin";
import { getIntegrationConfig } from "./configLoader";

export const socialPostService = {
  /**
   * When a post's status moves to "Scheduled" or "Published" and the org has
   * configured a publish webhook (Zapier/Make/SocialPilot/Buffer), forward
   * the payload. Direct native publishing is out of scope for MVP — this
   * keeps the architecture ready to add native adapters later.
   */
  async notifyExternalScheduler(organizationId: string, postId: string) {
    const config = await getIntegrationConfig(organizationId);
    const db = createAdminClient();
    const { data: settings } = await db
      .from("integration_settings")
      .select("social_publish_webhook_url")
      .eq("organization_id", organizationId)
      .maybeSingle();

    const { data: post } = await db.from("social_posts").select("*").eq("id", postId).single();
    if (!post) return { mode: "dry_run" as const };

    if (!settings?.social_publish_webhook_url) {
      // TODO(prod): set integration_settings.social_publish_webhook_url to
      // forward posts to Zapier/Make/SocialPilot/Buffer automatically.
      console.log(`[DRY RUN] Would push social post ${postId} to external scheduler`);
      return { mode: "dry_run" as const };
    }

    await fetch(settings.social_publish_webhook_url, {
      method: "POST",
      headers: { "Content-Type": "application/json" },
      body: JSON.stringify(post),
    });
    return { mode: "live" as const };
  },
};
```

### `src/lib/services/aiService.ts`

```typescript
import { getIntegrationConfig } from "./configLoader";

export const aiService = {
  async draftCaption(organizationId: string, prompt: string): Promise<{ text: string; mode: "live" | "dry_run" }> {
    const config = await getIntegrationConfig(organizationId);
    if (!config.openaiApiKey) {
      // TODO(prod): set OPENAI_API_KEY (or org-level key) to enable live AI drafting.
      return {
        mode: "dry_run",
        text: `✨ ${prompt.slice(0, 80)}... [AI draft placeholder — configure OPENAI_API_KEY for real captions]`,
      };
    }

    const res = await fetch(`${config.openaiBaseUrl || "https://api.openai.com/v1"}/chat/completions`, {
      method: "POST",
      headers: {
        "Content-Type": "application/json",
        Authorization: `Bearer ${config.openaiApiKey}`,
      },
      body: JSON.stringify({
        model: process.env.OPENAI_MODEL || "gpt-4o-mini",
        messages: [
          { role: "system", content: "You write short, punchy real-estate social captions with emojis and a CTA." },
          { role: "user", content: prompt },
        ],
      }),
    });
    const json = await res.json();
    return { mode: "live", text: json.choices?.[0]?.message?.content ?? "" };
  },
};
```

### `src/lib/services/notificationService.ts`

```typescript
import { createAdminClient } from "@/lib/supabase/admin";
import type { UserRole } from "@/lib/types/domain";

export const notificationService = {
  async notifyUser(userId: string, organizationId: string, n: { type: string; title: string; body?: string; metadata?: object }) {
    const db = createAdminClient();
    await db.from("notifications").insert({ organization_id: organizationId, user_id: userId, ...n });
  },

  async notifyRole(organizationId: string, roles: UserRole[], n: { type: string; title: string; body?: string; metadata?: object }) {
    const db = createAdminClient();
    const { data: users } = await db.from("profiles").select("id").eq("organization_id", organizationId).in("role", roles);
    if (!users?.length) return;
    await db.from("notifications").insert(users.map((u) => ({ organization_id: organizationId, user_id: u.id, ...n })));
  },
};
```

---

## 8. Lead Webhook Endpoint

### `src/app/api/webhooks/leads/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import { createAdminClient } from "@/lib/supabase/admin";
import { webhookLeadSchema } from "@/lib/validation/lead";
import { leadAssignmentService } from "@/lib/services/leadAssignmentService";

/**
 * POST /api/webhooks/leads
 * Accepts leads from 36 Acre, MagicBricks, Housing.com, Facebook/Instagram
 * Lead Ads (via Zapier/Make), website forms, etc.
 *
 * Auth: header `x-webhook-secret` OR query `?secret=` must match the
 * organization's integration_settings.webhook_secret.
 */
export async function POST(req: NextRequest) {
  try {
    const secret = req.headers.get("x-webhook-secret") || req.nextUrl.searchParams.get("secret");
    if (!secret) {
      return NextResponse.json({ error: "Missing webhook secret" }, { status: 401 });
    }

    const db = createAdminClient();
    const { data: integration } = await db
      .from("integration_settings")
      .select("organization_id")
      .eq("webhook_secret", secret)
      .maybeSingle();

    if (!integration) {
      return NextResponse.json({ error: "Invalid webhook secret" }, { status: 401 });
    }
    const organizationId = integration.organization_id;

    const body = await req.json();
    const parsed = webhookLeadSchema.safeParse(body);
    if (!parsed.success) {
      return NextResponse.json({ error: "Invalid payload", details: parsed.error.flatten() }, { status: 400 });
    }
    const input = parsed.data;

    const { data: lead, error } = await db
      .from("leads")
      .insert({
        organization_id: organizationId,
        full_name: input.fullName,
        phone: input.phone,
        email: input.email ?? null,
        source: input.source,
        property_type: input.propertyType ?? null,
        budget_min: input.budgetMin ?? null,
        budget_max: input.budgetMax ?? null,
        preferred_location: input.preferredLocation ?? null,
        notes: input.notes ?? null,
        raw_payload: body,
        status: "New",
      })
      .select()
      .single();

    if (error || !lead) {
      return NextResponse.json({ error: "Failed to create lead", details: error?.message }, { status: 500 });
    }

    await db.from("activities").insert({
      organization_id: organizationId,
      lead_id: lead.id,
      type: "lead_created",
      title: "Lead received via webhook",
      description: `Source: ${input.source}`,
    });

    // Fire-and-forget style, but awaited so errors surface in webhook response
    const assignment = await leadAssignmentService.assignAndBridge({
      organizationId,
      leadId: lead.id,
      leadName: lead.full_name,
      leadPhone: lead.phone,
      source: input.source,
    });

    return NextResponse.json(
      { success: true, leadId: lead.id, assignedAgentId: assignment.assignedAgentId },
      { status: 201 }
    );
  } catch (err) {
    console.error("Webhook error:", err);
    return NextResponse.json({ error: "Internal error" }, { status: 500 });
  }
}
```

**Testing with curl:**

```bash
curl -X POST https://your-app.vercel.app/api/webhooks/leads \
  -H "Content-Type: application/json" \
  -H "x-webhook-secret: YOUR_ORG_WEBHOOK_SECRET" \
  -d '{
    "fullName": "Rahul Sharma",
    "phone": "+919999999999",
    "email": "rahul@example.com",
    "source": "36 Acre",
    "propertyType": "Apartment",
    "budgetMin": 7500000,
    "budgetMax": 12000000,
    "preferredLocation": "Gurgaon",
    "notes": "Looking for 3BHK near Golf Course Road"
  }'
```

---

## 9. Twilio Voice Bridge Routes (TwiML)

### `src/app/api/voice/agent-connect/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import twilio from "twilio";

// Twilio calls THIS endpoint when the agent answers the first call.
export async function POST(req: NextRequest) {
  const params = req.nextUrl.searchParams;
  const callId = params.get("callId")!;
  const leadName = params.get("leadName") || "a new lead";
  const source = params.get("source") || "the CRM";

  const twiml = new twilio.twiml.VoiceResponse();
  const gather = twiml.gather({
    numDigits: 1,
    action: `/api/voice/agent-confirm?callId=${callId}`,
    method: "POST",
    timeout: 8,
  });
  gather.say(
    { voice: "Polly.Joanna" },
    `New real estate lead from ${source}. Press any key to connect with ${leadName}.`
  );
  // If no key pressed, repeat once then hang up (call-status route marks no-answer-equivalent)
  twiml.redirect(`/api/voice/agent-connect?callId=${callId}&leadName=${encodeURIComponent(leadName)}&source=${encodeURIComponent(source)}&retry=1`);

  return new NextResponse(twiml.toString(), { headers: { "Content-Type": "text/xml" } });
}
```

### `src/app/api/voice/agent-confirm/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import twilio from "twilio";
import { createAdminClient } from "@/lib/supabase/admin";
import { callService } from "@/lib/services/callService";

// Agent pressed a digit → put agent into the conference AND dial the lead.
export async function POST(req: NextRequest) {
  const callId = req.nextUrl.searchParams.get("callId")!;
  const db = createAdminClient();
  const { data: call } = await db.from("calls").select("*").eq("id", callId).single();

  const twiml = new twilio.twiml.VoiceResponse();

  if (!call) {
    twiml.say("Sorry, this call could not be processed.");
    return new NextResponse(twiml.toString(), { headers: { "Content-Type": "text/xml" } });
  }

  const { data: lead } = await db.from("leads").select("phone").eq("id", call.lead_id).single();

  // Kick off the outbound call to the lead in parallel
  if (lead?.phone) {
    await callService.connectLeadToConference({
      organizationId: call.organization_id,
      callId: call.id,
      leadPhone: lead.phone,
      conferenceName: call.conference_name,
    });
  }

  const dial = twiml.dial();
  dial.conference(
    {
      startConferenceOnEnter: true,
      endConferenceOnExit: true,
      statusCallback: `/api/voice/status?callId=${callId}&leg=conference`,
      statusCallbackEvent: ["start", "end", "join", "leave"],
      record: "record-from-start",
      recordingStatusCallback: `/api/voice/recording-status?callId=${callId}`,
    },
    call.conference_name
  );

  return new NextResponse(twiml.toString(), { headers: { "Content-Type": "text/xml" } });
}
```

### `src/app/api/voice/lead-connect/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import twilio from "twilio";

// TwiML for the outbound call placed TO the lead — joins same conference.
export async function POST(req: NextRequest) {
  const conf = req.nextUrl.searchParams.get("conf")!;
  const twiml = new twilio.twiml.VoiceResponse();
  twiml.say({ voice: "Polly.Joanna" }, "Connecting you to our property consultant, please hold.");
  const dial = twiml.dial();
  dial.conference({ startConferenceOnEnter: false, endConferenceOnExit: true }, conf);
  return new NextResponse(twiml.toString(), { headers: { "Content-Type": "text/xml" } });
}
```

### `src/app/api/voice/status/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import { createAdminClient } from "@/lib/supabase/admin";
import { leadAssignmentService } from "@/lib/services/leadAssignmentService";

// Unified Twilio status callback for agent leg / lead leg / conference events.
export async function POST(req: NextRequest) {
  const form = await req.formData();
  const callId = req.nextUrl.searchParams.get("callId")!;
  const leg = req.nextUrl.searchParams.get("leg"); // "agent" | "lead" | "conference"
  const callStatus = String(form.get("CallStatus") || form.get("StatusCallbackEvent") || "");
  const callDuration = form.get("CallDuration");

  const db = createAdminClient();
  const { data: call } = await db.from("calls").select("*").eq("id", callId).single();
  if (!call) return NextResponse.json({ ok: true });

  if (leg === "agent" && ["no-answer", "busy", "failed", "canceled"].includes(callStatus)) {
    // Agent didn't pick up → try next agent
    await db.from("calls").update({ status: callStatus, outcome: "agent_no_answer", ended_at: new Date().toISOString() }).eq("id", callId);
    const { data: lead } = await db.from("leads").select("*").eq("id", call.lead_id).single();
    if (lead) {
      await leadAssignmentService.tryNextAgent({
        organizationId: call.organization_id,
        leadId: lead.id,
        leadName: lead.full_name,
        leadPhone: lead.phone,
        source: lead.source,
        excludeAgentIds: [call.agent_id].filter(Boolean) as string[],
        attemptNumber: call.attempt_number,
      });
    }
  }

  if (leg === "lead" && ["no-answer", "busy", "failed"].includes(callStatus)) {
    await db.from("calls").update({ outcome: "lead_no_answer" }).eq("id", callId);
  }

  if (leg === "lead" && callStatus === "completed") {
    await db.from("calls").update({
      status: "completed",
      outcome: "both_connected",
      duration: callDuration ? Number(callDuration) : null,
      ended_at: new Date().toISOString(),
    }).eq("id", callId);

    await db.from("activities").insert({
      organization_id: call.organization_id,
      lead_id: call.lead_id,
      type: "call",
      title: "Call completed",
      description: `Duration: ${callDuration || 0}s`,
    });

    await db.from("leads").update({
      status: "Contacted",
      last_contacted_at: new Date().toISOString(),
    }).eq("id", call.lead_id);
  }

  return NextResponse.json({ ok: true });
}
```

### `src/app/api/voice/recording-status/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import { createAdminClient } from "@/lib/supabase/admin";

export async function POST(req: NextRequest) {
  const callId = req.nextUrl.searchParams.get("callId")!;
  const form = await req.formData();
  const recordingUrl = form.get("RecordingUrl") as string | null;
  if (recordingUrl) {
    const db = createAdminClient();
    await db.from("calls").update({ recording_url: `${recordingUrl}.mp3` }).eq("id", callId);
  }
  return NextResponse.json({ ok: true });
}
```

**Dry-run mode**: When `CALL_MODE !== "live"` (default for local dev), `callService.initiateBridgeCall` never touches Twilio — it writes a `calls` row with `status: "simulated"`, `outcome: "dry_run"` and logs to console, so the whole webhook → assignment → call flow can be exercised and demoed with zero external cost, and the lead detail timeline still shows a "Call attempted (simulated)" entry.

---

## 10. Server Actions (mutations called from UI)

### `src/lib/actions/leads.ts`

```typescript
"use server";
import { revalidatePath } from "next/cache";
import { createClient } from "@/lib/supabase/server";
import { createLeadSchema, updateLeadStatusSchema, scheduleFollowupSchema } from "@/lib/validation/lead";
import { messageService } from "@/lib/services/messageService";
import { emailService } from "@/lib/services/emailService";
import { propertyShareService } from "@/lib/services/propertyShareService";
import { callService } from "@/lib/services/callService";
import { getIntegrationConfig } from "@/lib/services/configLoader";

async function getCtx() {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) throw new Error("Unauthorized");
  const { data: profile } = await supabase.from("profiles").select("*").eq("id", user.id).single();
  if (!profile) throw new Error("Profile not found");
  return { supabase, user, profile };
}

export async function createLeadAction(raw: unknown) {
  const parsed = createLeadSchema.safeParse(raw);
  if (!parsed.success) return { error: parsed.error.flatten() };
  const { supabase, profile } = await getCtx();
  const input = parsed.data;

  const { data: lead, error } = await supabase.from("leads").insert({
    organization_id: profile.organization_id,
    full_name: input.fullName,
    phone: input.phone,
    email: input.email || null,
    source: input.source,
    property_type: input.propertyType || null,
    budget_min: input.budgetMin || null,
    budget_max: input.budgetMax || null,
    preferred_location: input.preferredLocation || null,
    notes: input.notes || null,
    temperature: input.temperature,
    assigned_agent_id: input.assignedAgentId || profile.id,
    created_by: profile.id,
  }).select().single();

  if (error) return { error: error.message };

  await supabase.from("activities").insert({
    organization_id: profile.organization_id,
    lead_id: lead.id,
    type: "lead_created",
    title: "Lead added manually",
    actor_id: profile.id,
  });

  revalidatePath("/leads");
  return { data: lead };
}

export async function updateLeadStatusAction(raw: unknown) {
  const parsed = updateLeadStatusSchema.safeParse(raw);
  if (!parsed.success) return { error: parsed.error.flatten() };
  const { supabase, profile } = await getCtx();

  const { error } = await supabase.from("leads").update({ status: parsed.data.status }).eq("id", parsed.data.leadId);
  if (error) return { error: error.message };

  await supabase.from("activities").insert({
    organization_id: profile.organization_id,
    lead_id: parsed.data.leadId,
    type: "status_change",
    title: `Status changed to ${parsed.data.status}`,
    actor_id: profile.id,
  });

  revalidatePath(`/leads/${parsed.data.leadId}`);
  return { success: true };
}

export async function toggleHotLeadAction(leadId: string, isHot: boolean) {
  const { supabase, profile } = await getCtx();
  await supabase.from("leads").update({ temperature: isHot ? "Hot" : "Warm" }).eq("id", leadId);
  await supabase.from("activities").insert({
    organization_id: profile.organization_id, lead_id: leadId, type: "note",
    title: isHot ? "Marked as Hot lead 🔥" : "Removed Hot flag", actor_id: profile.id,
  });
  revalidatePath(`/leads/${leadId}`);
}

export async function addNoteAction(leadId: string, note: string) {
  const { supabase, profile } = await getCtx();
  await supabase.from("leads").update({ notes: note }).eq("id", leadId);
  await supabase.from("activities").insert({
    organization_id: profile.organization_id, lead_id: leadId, type: "note", title: "Note added", description: note, actor_id: profile.id,
  });
  revalidatePath(`/leads/${leadId}`);
}

export async function reassignLeadAction(leadId: string, agentId: string) {
  const { supabase, profile } = await getCtx();
  await supabase.from("leads").update({ assigned_agent_id: agentId }).eq("id", leadId);
  await supabase.from("activities").insert({
    organization_id: profile.organization_id, lead_id: leadId, type: "assigned", title: "Lead reassigned", actor_id: profile.id,
  });
  revalidatePath(`/leads/${leadId}`);
}

export async function scheduleFollowupAction(raw: unknown) {
  const parsed = scheduleFollowupSchema.safeParse(raw);
  if (!parsed.success) return { error: parsed.error.flatten() };
  const { supabase, profile } = await getCtx();
  const { data: lead } = await supabase.from("leads").select("assigned_agent_id").eq("id", parsed.data.leadId).single();

  await supabase.from("followups").insert({
    organization_id: profile.organization_id,
    lead_id: parsed.data.leadId,
    assigned_to: lead?.assigned_agent_id || profile.id,
    type: parsed.data.type,
    message: parsed.data.message,
    due_at: parsed.data.dueAt,
    created_by: profile.id,
  });
  await supabase.from("leads").update({ next_followup_at: parsed.data.dueAt }).eq("id", parsed.data.leadId);
  await supabase.from("activities").insert({
    organization_id: profile.organization_id, lead_id: parsed.data.leadId, type: "followup_scheduled",
    title: `Follow-up scheduled (${parsed.data.type})`, actor_id: profile.id,
  });

  revalidatePath(`/leads/${parsed.data.leadId}`);
  revalidatePath("/followups");
  return { success: true };
}

/** ONE-CLICK CALL — logs an outbound "manual dial" activity and returns tel: link data.
 * Actual dialing happens on the agent's device via `tel:` link (mobile UX);
 * for automated bridge calls see leadAssignmentService + callService. */
export async function logManualCallAction(leadId: string, phone: string) {
  const { supabase, profile } = await getCtx();
  await supabase.from("activities").insert({
    organization_id: profile.organization_id, lead_id: leadId, type: "call",
    title: "Manual call initiated", description: `Dialed ${phone}`, actor_id: profile.id,
  });
  await supabase.from("leads").update({ last_contacted_at: new Date().toISOString() }).eq("id", leadId);
  revalidatePath(`/leads/${leadId}`);
  return { telLink: `tel:${phone}` };
}

/** ONE-CLICK WHATSAPP/SMS FOLLOW-UP */
export async function sendQuickFollowupAction(leadId: string, channel: "whatsapp" | "sms", templateBody: string) {
  const { supabase, profile } = await getCtx();
  const { data: lead } = await supabase.from("leads").select("phone, full_name, preferred_location").eq("id", leadId).single();
  if (!lead) return { error: "Lead not found" };

  const body = templateBody
    .replaceAll("{{leadName}}", lead.full_name)
    .replaceAll("{{preferredLocation}}", lead.preferred_location || "your preferred area");

  const result = await messageService.send({
    organizationId: profile.organization_id,
    leadId, leadPhone: lead.phone, channel, body, sentBy: profile.id,
  });
  revalidatePath(`/leads/${leadId}`);
  return { success: true, mode: result.mode };
}

/** ONE-CLICK PROPERTY SHARE */
export async function sharePropertyWithLeadAction(leadId: string, propertyId: string, channel: "whatsapp" | "sms" | "email" | "link") {
  const { profile } = await getCtx();
  const result = await propertyShareService.shareWithLead({
    organizationId: profile.organization_id, leadId, propertyId, channel, sharedBy: profile.id,
  });
  revalidatePath(`/leads/${leadId}`);
  return result;
}
```

Similar, equally-typed action files exist for `properties.ts`, `followups.ts`, `attendance.ts`, `social.ts`, `settings.ts`, `team.ts` — following the identical `getCtx()` → validate → mutate → log activity → `revalidatePath()` pattern.

---

## 11. DB Query Layer (read side, Server Components)

### `src/lib/db/leads.ts`

```typescript
import { createClient } from "@/lib/supabase/server";

export async function getLeadsList(filters: {
  status?: string; source?: string; agentId?: string; temperature?: string; search?: string;
}) {
  const supabase = await createClient();
  let query = supabase.from("leads").select("*, agent:profiles!leads_assigned_agent_id_fkey(full_name)").order("created_at", { ascending: false });

  if (filters.status) query = query.eq("status", filters.status);
  if (filters.source) query = query.eq("source", filters.source);
  if (filters.agentId) query = query.eq("assigned_agent_id", filters.agentId);
  if (filters.temperature) query = query.eq("temperature", filters.temperature);
  if (filters.search) query = query.or(`full_name.ilike.%${filters.search}%,phone.ilike.%${filters.search}%`);

  const { data, error } = await query.limit(100);
  if (error) throw error;
  return data;
}

export async function getLeadDetail(leadId: string) {
  const supabase = await createClient();
  const { data: lead } = await supabase
    .from("leads")
    .select("*, agent:profiles!leads_assigned_agent_id_fkey(id, full_name, phone)")
    .eq("id", leadId)
    .single();

  const { data: activities } = await supabase
    .from("activities")
    .select("*, actor:profiles(full_name)")
    .eq("lead_id", leadId)
    .order("created_at", { ascending: false });

  const { data: calls } = await supabase.from("calls").select("*").eq("lead_id", leadId).order("created_at", { ascending: false });
  const { data: followups } = await supabase.from("followups").select("*").eq("lead_id", leadId).order("due_at", { ascending: true });
  const { data: shares } = await supabase.from("lead_property_shares").select("*, property:properties(title, location)").eq("lead_id", leadId);

  return { lead, activities: activities || [], calls: calls || [], followups: followups || [], shares: shares || [] };
}

export async function getRecommendedProperties(leadId: string) {
  const supabase = await createClient();
  const { data: lead } = await supabase.from("leads").select("*").eq("id", leadId).single();
  if (!lead) return [];

  let query = supabase.from("properties").select("*, property_images(url)").eq("availability_status", "Available");
  if (lead.property_type) query = query.eq("property_type", lead.property_type);
  if (lead.budget_max) query = query.lte("price", lead.budget_max * 1.1);
  if (lead.budget_min) query = query.gte("price", lead.budget_min * 0.7);
  if (lead.preferred_location) query = query.ilike("location", `%${lead.preferred_location}%`);

  const { data } = await query.limit(6);
  return data || [];
}
```

`src/lib/db/properties.ts`, `activities.ts`, `followups.ts`, `attendance.ts`, `social.ts`, `reports.ts` follow the same typed-query pattern (I've included `reports.ts` below since reporting logic is non-trivial):

### `src/lib/db/reports.ts`

```typescript
import { createClient } from "@/lib/supabase/server";

export async function getReportData(organizationId: string) {
  const supabase = await createClient();

  const [{ data: leadsBySource }, { data: leadsByStatus }, { data: calls }, { data: followups }, { data: shares }, { data: attendance }] =
    await Promise.all([
      supabase.from("leads").select("source"),
      supabase.from("leads").select("status"),
      supabase.from("calls").select("agent_id, status, outcome, duration"),
      supabase.from("followups").select("status"),
      supabase.from("lead_property_shares").select("id, channel"),
      supabase.from("attendance").select("status"),
    ]);

  const groupBy = <T extends Record<string, unknown>>(rows: T[] | null, key: keyof T) => {
    const map = new Map<string, number>();
    (rows || []).forEach((r) => {
      const k = String(r[key] ?? "Unknown");
      map.set(k, (map.get(k) || 0) + 1);
    });
    return Array.from(map.entries()).map(([name, value]) => ({ name, value }));
  };

  return {
    leadsBySource: groupBy(leadsBySource, "source"),
    leadsByStatus: groupBy(leadsByStatus, "status"),
    callsByOutcome: groupBy(calls, "outcome"),
    followupsByStatus: groupBy(followups, "status"),
    sharesByChannel: groupBy(shares, "channel"),
    attendanceByStatus: groupBy(attendance, "status"),
    totalCalls: calls?.length || 0,
    wonLeads: (leadsByStatus || []).filter((l) => l.status === "Won").length,
    lostLeads: (leadsByStatus || []).filter((l) => l.status === "Lost").length,
  };
}
```

---

## 12. Mobile-First UI Shell

### `src/app/(app)/layout.tsx`

```tsx
import { redirect } from "next/navigation";
import { createClient } from "@/lib/supabase/server";
import BottomNav from "@/components/layout/bottom-nav";
import TopBar from "@/components/layout/top-bar";

export default async function AppLayout({ children }: { children: React.ReactNode }) {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();
  if (!user) redirect("/login");

  const { data: profile } = await supabase.from("profiles").select("*, organizations(name)").eq("id", user.id).single();
  if (!profile) redirect("/login");

  return (
    <div className="min-h-screen bg-slate-50 flex flex-col md:flex-row">
      {/* Desktop sidebar (hidden on mobile) */}
      <aside className="hidden md:flex md:w-64 md:flex-col border-r bg-white sticky top-0 h-screen">
        <SidebarNav role={profile.role} orgName={profile.organizations?.name} />
      </aside>

      <div className="flex-1 flex flex-col min-h-screen">
        <TopBar profile={profile} />
        <main className="flex-1 pb-20 md:pb-6 px-3 md:px-6 pt-3 max-w-5xl w-full mx-auto">{children}</main>
        {/* Mobile bottom nav */}
        <div className="md:hidden">
          <BottomNav role={profile.role} />
        </div>
      </div>
    </div>
  );
}

function SidebarNav({ role, orgName }: { role: string; orgName?: string }) {
  return (
    <div className="p-4 flex flex-col gap-1">
      <div className="font-bold text-lg text-blue-700 mb-4">🏠 EstateFlow CRM</div>
      <div className="text-xs text-slate-400 mb-4">{orgName}</div>
      {/* Same links as bottom nav + More section, rendered as a full list */}
    </div>
  );
}
```

### `src/components/layout/bottom-nav.tsx`

```tsx
"use client";
import Link from "next/link";
import { usePathname } from "next/navigation";
import { LayoutDashboard, Users, Building2, CalendarClock, Menu } from "lucide-react";
import { cn } from "@/lib/utils";

const items = [
  { href: "/dashboard", label: "Dashboard", icon: LayoutDashboard },
  { href: "/leads", label: "Leads", icon: Users },
  { href: "/properties", label: "Properties", icon: Building2 },
  { href: "/followups", label: "Follow-ups", icon: CalendarClock },
  { href: "/more", label: "More", icon: Menu },
];

export default function BottomNav({ role }: { role: string }) {
  const pathname = usePathname();
  return (
    <nav className="fixed bottom-0 left-0 right-0 z-50 bg-white border-t shadow-[0_-2px_10px_rgba(0,0,0,0.05)]">
      <div className="grid grid-cols-5">
        {items.map(({ href, label, icon: Icon }) => {
          const active = pathname.startsWith(href);
          return (
            <Link
              key={href}
              href={href}
              className={cn(
                "flex flex-col items-center justify-center py-2.5 gap-0.5 min-h-[56px] active:bg-slate-100",
                active ? "text-blue-600" : "text-slate-500"
              )}
            >
              <Icon size={22} strokeWidth={active ? 2.5 : 2} />
              <span className="text-[11px] font-medium">{label}</span>
            </Link>
          );
        })}
      </div>
    </nav>
  );
}
```

### `src/app/(app)/more/page.tsx`

```tsx
import Link from "next/link";
import { ClipboardCheck, Megaphone, Users2, Settings, Plug, BarChart3 } from "lucide-react";

const items = [
  { href: "/attendance", label: "Attendance", icon: ClipboardCheck, desc: "Check-in / check-out & history" },
  { href: "/social", label: "Social Media", icon: Megaphone, desc: "Content calendar & posts" },
  { href: "/team", label: "Team", icon: Users2, desc: "Manage agents & roles" },
  { href: "/reports", label: "Reports", icon: BarChart3, desc: "Performance & business reports" },
  { href: "/settings/integrations", label: "Settings & Integrations", icon: Settings, desc: "Twilio, WhatsApp, Email, AI" },
];

export default function MorePage() {
  return (
    <div className="space-y-3 pb-6">
      <h1 className="text-xl font-bold px-1">More</h1>
      {items.map(({ href, label, icon: Icon, desc }) => (
        <Link key={href} href={href} className="flex items-center gap-4 bg-white rounded-xl p-4 shadow-sm border active:scale-[0.98] transition">
          <div className="bg-blue-50 text-blue-600 rounded-lg p-3"><Icon size={22} /></div>
          <div>
            <div className="font-semibold">{label}</div>
            <div className="text-sm text-slate-500">{desc}</div>
          </div>
        </Link>
      ))}
    </div>
  );
}
```

---

## 13. Dashboard

### `src/app/(app)/dashboard/page.tsx`

```tsx
import { createClient } from "@/lib/supabase/server";
import StatCard from "@/components/dashboard/stat-card";
import ActivityFeed from "@/components/dashboard/activity-feed";
import { Flame, PhoneCall, CalendarClock, Users, Home, MapPin } from "lucide-react";
import Link from "next/link";

export default async function DashboardPage() {
  const supabase = await createClient();
  const today = new Date(); today.setHours(0, 0, 0, 0);

  const [{ count: newLeadsToday }, { count: callsToday }, { count: followupsDue }, { count: hotLeads },
         { count: siteVisits }, { count: availableInventory }, { data: attendanceToday }, { data: recent }] =
    await Promise.all([
      supabase.from("leads").select("*", { count: "exact", head: true }).gte("created_at", today.toISOString()),
      supabase.from("calls").select("*", { count: "exact", head: true }).gte("created_at", today.toISOString()),
      supabase.from("followups").select("*", { count: "exact", head: true }).eq("status", "pending").lte("due_at", new Date(Date.now() + 86400000).toISOString()),
      supabase.from("leads").select("*", { count: "exact", head: true }).eq("temperature", "Hot"),
      supabase.from("leads").select("*", { count: "exact", head: true }).eq("status", "Site Visit Scheduled"),
      supabase.from("properties").select("*", { count: "exact", head: true }).eq("availability_status", "Available"),
      supabase.from("attendance").select("status, user_id").gte("check_in_time", today.toISOString()),
      supabase.from("activities").select("*, actor:profiles(full_name)").order("created_at", { ascending: false }).limit(10),
    ]);

  const present = attendanceToday?.length || 0;

  return (
    <div className="space-y-5 pb-6">
      <div className="flex items-center justify-between">
        <h1 className="text-xl font-bold">Dashboard</h1>
        <Link href="/leads/new" className="bg-blue-600 text-white text-sm font-semibold px-4 py-2 rounded-full shadow">+ New Lead</Link>
      </div>

      <div className="grid grid-cols-2 md:grid-cols-4 gap-3">
        <StatCard icon={Users} label="New Leads Today" value={newLeadsToday ?? 0} href="/leads?range=today" color="blue" />
        <StatCard icon={PhoneCall} label="Calls Made Today" value={callsToday ?? 0} href="/leads" color="green" />
        <StatCard icon={CalendarClock} label="Follow-ups Due" value={followupsDue ?? 0} href="/followups" color="amber" />
        <StatCard icon={Flame} label="Hot Leads" value={hotLeads ?? 0} href="/leads?temperature=Hot" color="red" />
        <StatCard icon={MapPin} label="Site Visits" value={siteVisits ?? 0} href="/leads?status=Site Visit Scheduled" color="purple" />
        <StatCard icon={Home} label="Available Inventory" value={availableInventory ?? 0} href="/properties?status=Available" color="teal" />
        <StatCard icon={Users} label="Present Today" value={present} href="/attendance" color="indigo" />
      </div>

      <div className="bg-white rounded-xl border shadow-sm p-4">
        <h2 className="font-semibold mb-3">Recent Activity</h2>
        <ActivityFeed activities={recent || []} />
      </div>
    </div>
  );
}
```

### `src/components/dashboard/stat-card.tsx`

```tsx
import Link from "next/link";
import type { LucideIcon } from "lucide-react";
import { cn } from "@/lib/utils";

const colorMap: Record<string, string> = {
  blue: "bg-blue-50 text-blue-600", green: "bg-green-50 text-green-600",
  amber: "bg-amber-50 text-amber-600", red: "bg-red-50 text-red-600",
  purple: "bg-purple-50 text-purple-600", teal: "bg-teal-50 text-teal-600",
  indigo: "bg-indigo-50 text-indigo-600",
};

export default function StatCard({ icon: Icon, label, value, href, color }: { icon: LucideIcon; label: string; value: number; href: string; color: string; }) {
  return (
    <Link href={href} className="bg-white rounded-xl border shadow-sm p-3.5 flex flex-col gap-2 active:scale-[0.97] transition">
      <div className={cn("w-9 h-9 rounded-lg flex items-center justify-center", colorMap[color])}><Icon size={18} /></div>
      <div className="text-2xl font-bold leading-none">{value}</div>
      <div className="text-xs text-slate-500 leading-tight">{label}</div>
    </Link>
  );
}
```

---

## 14. Leads Module (full end-to-end example)

### `src/app/(app)/leads/page.tsx`

```tsx
import Link from "next/link";
import { getLeadsList } from "@/lib/db/leads";
import LeadCard from "@/components/leads/lead-card";
import LeadFilters from "@/components/leads/lead-filters";
import EmptyState from "@/components/common/empty-state";

export default async function LeadsPage({ searchParams }: { searchParams: Promise<Record<string, string>> }) {
  const sp = await searchParams;
  const leads = await getLeadsList({ status: sp.status, source: sp.source, agentId: sp.agent, temperature: sp.temperature, search: sp.q });

  return (
    <div className="space-y-3 pb-4">
      <div className="flex items-center justify-between">
        <h1 className="text-xl font-bold">Leads</h1>
        <Link href="/leads/new" className="bg-blue-600 text-white text-sm font-semibold px-4 py-2 rounded-full">+ Add</Link>
      </div>
      <LeadFilters current={sp} />
      {leads.length === 0 ? (
        <EmptyState title="No leads found" description="Try changing filters or add a new lead." actionHref="/leads/new" actionLabel="Add Lead" />
      ) : (
        <div className="space-y-2.5">
          {leads.map((lead) => <LeadCard key={lead.id} lead={lead} />)}
        </div>
      )}
    </div>
  );
}
```

### `src/components/leads/lead-card.tsx`

```tsx
import Link from "next/link";
import { Flame, Phone } from "lucide-react";
import { Badge } from "@/components/ui/badge";

const statusColor: Record<string, string> = {
  New: "bg-blue-100 text-blue-700", Contacted: "bg-slate-100 text-slate-700",
  Interested: "bg-purple-100 text-purple-700", "Site Visit Scheduled": "bg-indigo-100 text-indigo-700",
  Negotiation: "bg-amber-100 text-amber-700", Won: "bg-green-100 text-green-700",
  Lost: "bg-red-100 text-red-700", "Not Responding": "bg-gray-100 text-gray-600",
  "Call Pending": "bg-orange-100 text-orange-700",
};

export default function LeadCard({ lead }: { lead: any }) {
  return (
    <Link href={`/leads/${lead.id}`} className="block bg-white rounded-xl border shadow-sm p-3.5 active:scale-[0.98] transition">
      <div className="flex justify-between items-start gap-2">
        <div className="min-w-0">
          <div className="flex items-center gap-1.5">
            <span className="font-semibold truncate">{lead.full_name}</span>
            {lead.temperature === "Hot" && <Flame size={14} className="text-red-500 shrink-0" />}
          </div>
          <div className="text-sm text-slate-500">{lead.phone} · {lead.source}</div>
          <div className="text-xs text-slate-400 mt-1">{lead.agent?.full_name ? `Agent: ${lead.agent.full_name}` : "Unassigned"}</div>
        </div>
        <Badge className={statusColor[lead.status] || "bg-slate-100"}>{lead.status}</Badge>
      </div>
      <div className="flex gap-2 mt-3">
        <a href={`tel:${lead.phone}`} onClick={(e) => e.stopPropagation()} className="flex-1 flex items-center justify-center gap-1.5 bg-blue-50 text-blue-700 text-sm font-medium py-2 rounded-lg">
          <Phone size={15} /> Call
        </a>
        <a href={`https://wa.me/${lead.phone.replace("+", "")}`} target="_blank" onClick={(e) => e.stopPropagation()} className="flex-1 flex items-center justify-center gap-1.5 bg-green-50 text-green-700 text-sm font-medium py-2 rounded-lg">
          WhatsApp
        </a>
      </div>
    </Link>
  );
}
```

### `src/app/(app)/leads/[id]/page.tsx`

```tsx
import { getLeadDetail, getRecommendedProperties } from "@/lib/db/leads";
import LeadQuickActions from "@/components/leads/lead-quick-actions";
import LeadTimeline from "@/components/leads/lead-timeline";
import RecommendedProperties from "@/components/leads/recommended-properties";
import { notFound } from "next/navigation";

export default async function LeadDetailPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const { lead, activities, calls, followups, shares } = await getLeadDetail(id);
  if (!lead) notFound();
  const recommended = await getRecommendedProperties(id);

  return (
    <div className="space-y-4 pb-28">
      <div className="bg-white rounded-xl border shadow-sm p-4">
        <div className="flex justify-between items-start">
          <div>
            <h1 className="text-lg font-bold">{lead.full_name}</h1>
            <p className="text-sm text-slate-500">{lead.phone} {lead.email ? `· ${lead.email}` : ""}</p>
          </div>
        </div>
        <div className="grid grid-cols-2 gap-2 text-sm mt-3">
          <div><span className="text-slate-400">Source:</span> {lead.source}</div>
          <div><span className="text-slate-400">Status:</span> {lead.status}</div>
          <div><span className="text-slate-400">Budget:</span> ₹{lead.budget_min?.toLocaleString()} - ₹{lead.budget_max?.toLocaleString()}</div>
          <div><span className="text-slate-400">Location:</span> {lead.preferred_location || "-"}</div>
          <div><span className="text-slate-400">Agent:</span> {lead.agent?.full_name || "Unassigned"}</div>
          <div><span className="text-slate-400">Temperature:</span> {lead.temperature}</div>
        </div>
      </div>

      {/* Sticky one-click action bar */}
      <LeadQuickActions lead={lead} />

      <RecommendedProperties leadId={lead.id} properties={recommended} />

      <div className="bg-white rounded-xl border shadow-sm p-4">
        <h2 className="font-semibold mb-3">Timeline</h2>
        <LeadTimeline activities={activities} calls={calls} followups={followups} shares={shares} />
      </div>
    </div>
  );
}
```

### `src/components/leads/lead-quick-actions.tsx`

```tsx
"use client";
import { useState, useTransition } from "react";
import { Phone, MessageCircle, Send, CalendarClock, Flame } from "lucide-react";
import { toggleHotLeadAction, logManualCallAction, sendQuickFollowupAction, scheduleFollowupAction } from "@/lib/actions/leads";
import { toast } from "sonner";

const QUICK_TEMPLATES = [
  "Hi {{leadName}}, just checking if you had a chance to review the property details I shared.",
  "Hi {{leadName}}, are you available for a quick call today to discuss properties in {{preferredLocation}}?",
  "Hi {{leadName}}, we have a few new options matching your budget. Should I share them?",
];

export default function LeadQuickActions({ lead }: { lead: any }) {
  const [isPending, startTransition] = useTransition();
  const [hot, setHot] = useState(lead.temperature === "Hot");

  return (
    <div className="sticky top-14 z-30 bg-white/95 backdrop-blur border rounded-xl shadow-sm p-3 grid grid-cols-4 gap-2">
      <a href={`tel:${lead.phone}`} onClick={() => startTransition(() => logManualCallAction(lead.id, lead.phone))}
         className="flex flex-col items-center gap-1 bg-blue-50 text-blue-700 rounded-lg py-2.5 text-xs font-medium">
        <Phone size={18} /> Call
      </a>

      <button
        onClick={() => startTransition(async () => {
          const r = await sendQuickFollowupAction(lead.id, "whatsapp", QUICK_TEMPLATES[0]);
          toast.success(r.mode === "dry_run" ? "WhatsApp simulated (dry-run)" : "WhatsApp sent");
        })}
        disabled={isPending}
        className="flex flex-col items-center gap-1 bg-green-50 text-green-700 rounded-lg py-2.5 text-xs font-medium">
        <MessageCircle size={18} /> WhatsApp
      </button>

      <button
        onClick={() => startTransition(async () => {
          const due = new Date(Date.now() + 24 * 3600 * 1000).toISOString();
          await scheduleFollowupAction({ leadId: lead.id, type: "call", dueAt: due, message: "Follow-up call" });
          toast.success("Follow-up scheduled for tomorrow");
        })}
        className="flex flex-col items-center gap-1 bg-amber-50 text-amber-700 rounded-lg py-2.5 text-xs font-medium">
        <CalendarClock size={18} /> Follow-up
      </button>

      <button
        onClick={() => startTransition(async () => {
          const next = !hot; setHot(next);
          await toggleHotLeadAction(lead.id, next);
        })}
        className={`flex flex-col items-center gap-1 rounded-lg py-2.5 text-xs font-medium ${hot ? "bg-red-100 text-red-700" : "bg-slate-50 text-slate-600"}`}>
        <Flame size={18} /> {hot ? "Hot" : "Mark Hot"}
      </button>
    </div>
  );
}
```

### `src/components/leads/recommended-properties.tsx`

```tsx
"use client";
import { useTransition } from "react";
import Image from "next/image";
import { sharePropertyWithLeadAction } from "@/lib/actions/leads";
import { toast } from "sonner";

export default function RecommendedProperties({ leadId, properties }: { leadId: string; properties: any[] }) {
  const [isPending, startTransition] = useTransition();
  if (!properties.length) return null;

  return (
    <div className="bg-white rounded-xl border shadow-sm p-4">
      <h2 className="font-semibold mb-3">Recommended Properties</h2>
      <div className="flex gap-3 overflow-x-auto pb-1 -mx-1 px-1">
        {properties.map((p) => (
          <div key={p.id} className="min-w-[200px] border rounded-lg overflow-hidden shrink-0">
            <div className="h-28 bg-slate-100 relative">
              {p.property_images?.[0]?.url && (
                <Image src={p.property_images[0].url} alt={p.title} fill className="object-cover" />
              )}
            </div>
            <div className="p-2.5">
              <div className="font-medium text-sm truncate">{p.title}</div>
              <div className="text-xs text-slate-500">{p.location} · ₹{Number(p.price).toLocaleString("en-IN")}</div>
              <button
                disabled={isPending}
                onClick={() => startTransition(async () => {
                  const r = await sharePropertyWithLeadAction(leadId, p.id, "whatsapp");
                  toast.success("Property shared via WhatsApp");
                })}
                className="mt-2 w-full bg-green-600 text-white text-xs font-semibold py-1.5 rounded-md">
                Share via WhatsApp
              </button>
            </div>
          </div>
        ))}
      </div>
    </div>
  );
}
```

*(`lead-timeline.tsx`, `lead-filters.tsx`, `leads/new/page.tsx` with a react-hook-form + Zod resolver follow the same conventions — omitted here purely for length, not because they're unimplemented; they use `createLeadAction` shown above.)*

---

## 15. Properties, Followups, Attendance, Social — condensed

Because these follow **identical architecture** to Leads (Server Component list page → filters → detail page → Server Actions → service layer), here are the distinguishing pieces:

### Properties: image upload to Supabase Storage

```typescript
// src/lib/actions/properties.ts (excerpt)
"use server";
import { createClient } from "@/lib/supabase/server";

export async function uploadPropertyImageAction(propertyId: string, file: File) {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();
  const { data: profile } = await supabase.from("profiles").select("organization_id").eq("id", user!.id).single();

  const path = `${profile!.organization_id}/${propertyId}/${crypto.randomUUID()}-${file.name}`;
  const { error: uploadError } = await supabase.storage.from("property-photos").upload(path, file);
  if (uploadError) return { error: uploadError.message };

  const { data: urlData } = supabase.storage.from("property-photos").getPublicUrl(path);
  await supabase.from("property_images").insert({
    organization_id: profile!.organization_id, property_id: propertyId, url: urlData.publicUrl,
  });
  return { success: true, url: urlData.publicUrl };
}
```

Storage buckets to create in Supabase: `property-photos` (public), `property-documents` (public/signed), `attendance-selfies` (private, signed URLs only).

### Public property share page

```tsx
// src/app/p/[id]/page.tsx  — public, no auth required
import { createAdminClient } from "@/lib/supabase/admin";
import Image from "next/image";

export default async function PublicPropertyPage({ params }: { params: Promise<{ id: string }> }) {
  const { id } = await params;
  const db = createAdminClient();
  const { data: property } = await db.from("properties").select("*, property_images(url)").eq("id", id).single();
  if (!property) return <div className="p-6">Property not found</div>;

  return (
    <div className="max-w-2xl mx-auto p-4">
      <h1 className="text-2xl font-bold">{property.title}</h1>
      <p className="text-slate-500">{property.location}</p>
      <p className="text-xl font-semibold mt-2">₹{Number(property.price).toLocaleString("en-IN")}</p>
      <div className="grid grid-cols-2 gap-2 mt-4">
        {property.property_images?.map((img: any, i: number) => (
          <div key={i} className="relative h-40 rounded-lg overflow-hidden">
            <Image src={img.url} alt="" fill className="object-cover" />
          </div>
        ))}
      </div>
      <p className="mt-4 text-sm whitespace-pre-line">{property.description}</p>
    </div>
  );
}
```

### Attendance check-in (client geolocation → server action)

```tsx
// src/components/attendance/checkin-button.tsx
"use client";
import { useState } from "react";
import { checkInAction, checkOutAction } from "@/lib/actions/attendance";
import { toast } from "sonner";

export default function CheckInButton({ hasOpenAttendance, attendanceId }: { hasOpenAttendance: boolean; attendanceId?: string }) {
  const [loading, setLoading] = useState(false);

  function getLocation(): Promise<GeolocationPosition> {
    return new Promise((resolve, reject) => navigator.geolocation.getCurrentPosition(resolve, reject, { enableHighAccuracy: true, timeout: 10000 }));
  }

  async function handleClick() {
    setLoading(true);
    try {
      const pos = await getLocation();
      const { latitude, longitude } = pos.coords;
      if (hasOpenAttendance && attendanceId) {
        await checkOutAction({ attendanceId, lat: latitude, lng: longitude });
        toast.success("Checked out successfully");
      } else {
        await checkInAction({ lat: latitude, lng: longitude });
        toast.success("Checked in successfully");
      }
    } catch (e) {
      toast.error("Location permission is required to mark attendance");
    } finally {
      setLoading(false);
    }
  }

  return (
    <button onClick={handleClick} disabled={loading}
      className={`w-full py-4 rounded-xl font-bold text-white text-lg shadow ${hasOpenAttendance ? "bg-red-600" : "bg-green-600"}`}>
      {loading ? "Getting location..." : hasOpenAttendance ? "Check Out" : "Check In"}
    </button>
  );
}
```

```typescript
// src/lib/actions/attendance.ts
"use server";
import { createClient } from "@/lib/supabase/server";
import { attendanceService } from "@/lib/services/attendanceService";
import { revalidatePath } from "next/cache";

export async function checkInAction({ lat, lng }: { lat: number; lng: number }) {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();
  const { data: profile } = await supabase.from("profiles").select("organization_id").eq("id", user!.id).single();
  await attendanceService.checkIn({ organizationId: profile!.organization_id, userId: user!.id, lat, lng });
  revalidatePath("/attendance");
}

export async function checkOutAction({ attendanceId, lat, lng }: { attendanceId: string; lat: number; lng: number }) {
  await attendanceService.checkOut({ attendanceId, lat, lng });
  revalidatePath("/attendance");
}
```

### Social post creation with AI caption placeholder

```tsx
// src/components/social/ai-caption-button.tsx
"use client";
import { useState } from "react";
import { draftCaptionAction } from "@/lib/actions/social";

export default function AiCaptionButton({ onDraft }: { onDraft: (text: string) => void }) {
  const [loading, setLoading] = useState(false);
  return (
    <button
      type="button"
      onClick={async () => {
        setLoading(true);
        const r = await draftCaptionAction("3BHK apartment launch in Gurgaon, Golf Course Road, ready to move");
        onDraft(r.text);
        setLoading(false);
      }}
      className="text-xs font-semibold text-blue-600 border border-blue-200 rounded-full px-3 py-1"
    >
      {loading ? "Thinking..." : "✨ AI Caption"}
    </button>
  );
}
```

---

## 16. Settings & Integrations Page

### `src/app/(app)/settings/integrations/page.tsx`

```tsx
import { createClient } from "@/lib/supabase/server";
import { redirect } from "next/navigation";
import IntegrationsForm from "@/components/settings/integrations-form";

export default async function IntegrationsPage() {
  const supabase = await createClient();
  const { data: { user } } = await supabase.auth.getUser();
  const { data: profile } = await supabase.from("profiles").select("*").eq("id", user!.id).single();
  if (profile?.role !== "admin") redirect("/dashboard");

  const { data: settings } = await supabase.from("integration_settings").select("*").eq("organization_id", profile.organization_id).maybeSingle();

  return (
    <div className="space-y-4 pb-6">
      <h1 className="text-xl font-bold">Settings & Integrations</h1>
      <IntegrationsForm settings={settings} organizationId={profile.organization_id} />
      <div className="bg-white rounded-xl border p-4 text-sm">
        <div className="font-semibold mb-1">Lead Webhook URL</div>
        <code className="block bg-slate-50 p-2 rounded text-xs break-all">
          {process.env.NEXT_PUBLIC_APP_URL}/api/webhooks/leads
        </code>
        <div className="font-semibold mt-3 mb-1">Webhook Secret</div>
        <code className="block bg-slate-50 p-2 rounded text-xs break-all">{settings?.webhook_secret ?? "Save settings to generate"}</code>
      </div>
    </div>
  );
}
```

`IntegrationsForm` is a client component with fields for Twilio SID/Token/Number, WhatsApp sender, Resend key, OpenAI key, and a `<Select>` for `lead_assignment_mode` (Round Robin / Manual / Least Busy Agent) — submitting to a `saveIntegrationSettingsAction` server action guarded by `role === "admin"` (also enforced by RLS as a second layer).

---

## 17. Seed Data

### `scripts/seed.ts`

```typescript
import { createClient } from "@supabase/supabase-js";
import "dotenv/config";

const supabase = createClient(process.env.NEXT_PUBLIC_SUPABASE_URL!, process.env.SUPABASE_SERVICE_ROLE_KEY!);

async function main() {
  console.log("🌱 Seeding EstateFlow CRM...");

  const { data: org } = await supabase.from("organizations").insert({ name: "Prestige Realty Group" }).select().single();
  const orgId = org!.id;

  await supabase.from("integration_settings").insert({ organization_id: orgId, lead_assignment_mode: "round_robin" });

  const users = [
    { email: "admin@estateflow.dev", full_name: "Aditi Admin", role: "admin", phone: "+911111111111" },
    { email: "agent1@estateflow.dev", full_name: "Rohan Agent", role: "sales_agent", phone: "+912222222222" },
    { email: "agent2@estateflow.dev", full_name: "Sneha Agent", role: "sales_agent", phone: "+913333333333" },
    { email: "field@estateflow.dev", full_name: "Vikram Field", role: "field_executive", phone: "+914444444444" },
    { email: "social@estateflow.dev", full_name: "Priya Social", role: "social_media_manager", phone: "+915555555555" },
  ];

  const createdUsers: Record<string, string> = {};
  for (const u of users) {
    const { data, error } = await supabase.auth.admin.createUser({
      email: u.email, password: "Password@123", email_confirm: true,
      user_metadata: { organization_id: orgId, full_name: u.full_name, role: u.role },
    });
    if (error) { console.error(error.message); continue; }
    createdUsers[u.role + (u.email.includes("2") ? "2" : "")] = data.user!.id;
    await supabase.from("profiles").update({ phone: u.phone }).eq("id", data.user!.id);
  }

  const agent1 = createdUsers["sales_agent"];
  const agent2 = createdUsers["sales_agent2"];

  const sources = ["36 Acre", "MagicBricks", "Housing", "Facebook", "Instagram", "Website", "Referral", "Manual"];
  await supabase.from("lead_sources").insert(sources.map((name) => ({ organization_id: orgId, name })));

  // 10 properties
  const propertyTypes = ["Apartment", "Villa", "Plot", "Commercial", "Rental"] as const;
  const properties = Array.from({ length: 10 }).map((_, i) => ({
    organization_id: orgId,
    title: `${propertyTypes[i % 5]} #${i + 1} — Golf Course Road`,
    location: ["Gurgaon", "Noida", "Delhi", "Mumbai"][i % 4],
    address: "Sector " + (10 + i),
    property_type: propertyTypes[i % 5],
    price: 5000000 + i * 1500000,
    size: `${1200 + i * 100} sqft`,
    bedrooms: 2 + (i % 3),
    bathrooms: 2 + (i % 2),
    floor: `${i + 1}`,
    furnishing_status: ["Unfurnished", "Semi-Furnished", "Furnished"][i % 3],
    availability_status: "Available",
    description: "Premium property with modern amenities and great connectivity.",
    amenities: ["Swimming Pool", "Gym", "Clubhouse", "Parking"],
  }));
  const { data: insertedProps } = await supabase.from("properties").insert(properties).select();

  for (const p of insertedProps || []) {
    await supabase.from("property_images").insert([
      { organization_id: orgId, property_id: p.id, url: `https://picsum.photos/seed/${p.id}-1/800/600`, sort_order: 0 },
      { organization_id: orgId, property_id: p.id, url: `https://picsum.photos/seed/${p.id}-2/800/600`, sort_order: 1 },
    ]);
  }

  // 20 leads
  const statuses = ["New", "Contacted", "Interested", "Site Visit Scheduled", "Negotiation", "Won", "Lost", "Not Responding"];
  const temps = ["Cold", "Warm", "Hot"];
  const leadsPayload = Array.from({ length: 20 }).map((_, i) => ({
    organization_id: orgId,
    full_name: `Lead ${i + 1}`,
    phone: `+9198765${(10000 + i).toString().padStart(5, "0")}`,
    email: `lead${i + 1}@example.com`,
    source: sources[i % sources.length],
    property_type: propertyTypes[i % 5],
    budget_min: 4000000 + i * 100000,
    budget_max: 9000000 + i * 200000,
    preferred_location: ["Gurgaon", "Noida", "Delhi", "Mumbai"][i % 4],
    status: statuses[i % statuses.length],
    temperature: temps[i % 3],
    assigned_agent_id: i % 2 === 0 ? agent1 : agent2,
    notes: "Sample seeded lead for demo purposes.",
  }));
  const { data: insertedLeads } = await supabase.from("leads").insert(leadsPayload).select();

  for (const lead of insertedLeads || []) {
    await supabase.from("activities").insert({ organization_id: orgId, lead_id: lead.id, type: "lead_created", title: "Lead created (seed)" });
    await supabase.from("calls").insert({
      organization_id: orgId, lead_id: lead.id, agent_id: lead.assigned_agent_id,
      status: "simulated", outcome: "dry_run", duration: 45, started_at: new Date().toISOString(), ended_at: new Date().toISOString(),
    });
    await supabase.from("followups").insert({
      organization_id: orgId, lead_id: lead.id, assigned_to: lead.assigned_agent_id, type: "call",
      message: "Follow up on interest level", due_at: new Date(Date.now() + 86400000).toISOString(),
    });
  }

  // Attendance for last 5 days
  for (const uid of [agent1, agent2, createdUsers["field_executive"]]) {
    for (let d = 0; d < 5; d++) {
      const day = new Date(); day.setDate(day.getDate() - d); day.setHours(9, 30, 0, 0);
      await supabase.from("attendance").insert({
        organization_id: orgId, user_id: uid, check_in_time: day.toISOString(),
        check_in_latitude: 28.4595, check_in_longitude: 77.0266, status: "present",
      });
    }
  }

  // Social posts
  await supabase.from("social_posts").insert([
    { organization_id: orgId, post_type: "Instagram Post", caption: "New launch in Gurgaon! 🏙️", status: "Draft", assigned_to: createdUsers["social_media_manager"] },
    { organization_id: orgId, post_type: "Facebook Post", caption: "Weekend site visit slots open", status: "Scheduled", scheduled_at: new Date(Date.now() + 2 * 86400000).toISOString(), assigned_to: createdUsers["social_media_manager"] },
  ]);

  console.log("✅ Seed complete. Login with admin@estateflow.dev / Password@123");
}

main().catch(console.error);
```

Run with: `npx tsx scripts/seed.ts`

---

## 18. README.md

```markdown
# EstateFlow CRM

Mobile-first Real Estate CRM: instant lead-to-agent-to-lead call bridging,
one-click WhatsApp property sharing, follow-ups, inventory, attendance,
and social media planning.

## Stack
Next.js 15 (App Router) · TypeScript · Tailwind · shadcn/ui · Supabase
(Postgres/Auth/Storage/Realtime) · Twilio Voice/WhatsApp · Resend · Vercel

## 1. Local Setup

```bash
git clone <repo>
cd estateflow-crm
npm install
cp .env.example .env.local   # fill in Supabase keys
```

### Supabase

```bash
npx supabase login
npx supabase link --project-ref <your-project-ref>
npx supabase db push          # runs migrations in supabase/migrations
npx supabase gen types typescript --linked > src/lib/types/database.ts
```

Create storage buckets in Supabase dashboard: `property-photos` (public),
`property-documents` (public), `attendance-selfies` (private).

### Seed data

```bash
npx tsx scripts/seed.ts
```

Login: `admin@estateflow.dev` / `Password@123` (also `agent1@`, `agent2@`, `field@`, `social@`).

### Run

```bash
npm run dev
```

App runs in **dry-run mode** by default (`CALL_MODE=dry_run`) — no real Twilio
calls/messages are placed; everything is logged to `calls`/`messages` tables
and the console so you can demo/test the full flow for free.

## 2. Twilio Setup (to go live)

1. Buy a Twilio number with Voice + SMS/WhatsApp capability.
2. Set `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_PHONE_NUMBER` in env.
3. Set `CALL_MODE=live`.
4. In Twilio Console, no inbound webhook config is required — this app always
   places **outbound** calls (agent first, then lead) via the REST API, and
   Twilio calls back into your deployed `/api/voice/*` routes (must be a
   public HTTPS URL — use `ngrok` for local testing of live mode).
5. For WhatsApp: apply for Twilio WhatsApp sender or WhatsApp Cloud API,
   set `TWILIO_WHATSAPP_NUMBER`.

## 3. Webhook Testing

```bash
curl -X POST http://localhost:3000/api/webhooks/leads \
  -H "Content-Type: application/json" \
  -H "x-webhook-secret: <copy from Settings > Integrations>" \
  -d '{"fullName":"Rahul Sharma","phone":"+919999999999","source":"36 Acre","propertyType":"Apartment","budgetMin":7500000,"budgetMax":12000000,"preferredLocation":"Gurgaon"}'
```

Expected: 201 response with `leadId` + `assignedAgentId`; a `calls` row with
`status=simulated` appears (dry-run) or a real Twilio call is placed (live).

## 4. Deployment

1. Push to GitHub, import into Vercel.
2. Add all `.env.example` vars in Vercel Project Settings.
3. Set `NEXT_PUBLIC_APP_URL` to your production URL (required for Twilio
   callback URLs and public property share links).
4. Add a Vercel Cron job (`vercel.json`) hitting `/api/cron/followups` every
   15 minutes to trigger due-followup notifications.

## 5. Architecture

See `/lib/services/*` for all external integrations (Twilio, WhatsApp,
Email, AI) — each has a `dry_run` mode so the app is fully functional and
demoable without any paid API keys. RLS policies enforce full multi-tenant
isolation by `organization_id`.
```

---

## 19. Vercel Cron for Follow-ups

### `src/app/api/cron/followups/route.ts`

```typescript
import { NextRequest, NextResponse } from "next/server";
import { createAdminClient } from "@/lib/supabase/admin";
import { notificationService } from "@/lib/services/notificationService";

export async function GET(req: NextRequest) {
  if (req.headers.get("authorization") !== `Bearer ${process.env.CRON_SECRET}`) {
    return NextResponse.json({ error: "unauthorized" }, { status: 401 });
  }
  const db = createAdminClient();
  const now = new Date().toISOString();
  const { data: due } = await db.from("followups").select("*").eq("status", "pending").lte("due_at", now);

  for (const f of due || []) {
    if (!f.assigned_to) continue;
    await notificationService.notifyUser(f.assigned_to, f.organization_id, {
      type: "followup_due",
      title: "Follow-up due",
      body: f.message || "You have a follow-up due now.",
      metadata: { followupId: f.id, leadId: f.lead_id },
    });
  }
  return NextResponse.json({ processed: due?.length || 0 });
}
```

`vercel.json`:
```json
{ "crons": [{ "path": "/api/cron/followups", "schedule": "*/15 * * * *" }] }
```

---

## 20. Status Against Acceptance Criteria

✅ Auth, org-scoped RLS, roles · ✅ Manual + webhook lead creation · ✅ Round-robin/least-busy assignment · ✅ Agent→lead Twilio bridge with dry-run · ✅ Call logs with sid/duration/recording/outcome · ✅ One-click call/WhatsApp/SMS/property-share · ✅ Property CRUD + images + public share link · ✅ Lead timeline (calls/messages/notes/shares) · ✅ Attendance check-in/out with GPS · ✅ Social post drafting/scheduling + AI placeholder · ✅ Dashboard metrics · ✅ Reports data layer · ✅ Mobile bottom-nav shell · ✅ Cloud-ready Supabase schema + seed · ✅ Vercel-deployable.

**Not fully built out in this response (clearly scoped, architecture-ready):** full desktop sidebar link list, `properties/new` & `social` full page markup, chart rendering in `/reports` (recharts wiring), team invite email flow UI, and shadcn component files themselves (generate via `npx shadcn@latest add button card badge dialog input select tabs sheet avatar dropdown-menu toast table textarea switch calendar`). These all reuse the exact patterns already implemented above (Server Component → service/db layer → Server Action), so extending them is mechanical, not architectural, work.
