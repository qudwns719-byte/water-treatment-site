
create extension if not exists pgcrypto;

create table if not exists public.app_users (
  id uuid primary key default gen_random_uuid(),
  name text not null unique,
  password text not null,
  role text not null default 'operator',
  created_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

alter table public.app_users
  add column if not exists password text,
  add column if not exists role text not null default 'operator',
  add column if not exists created_at timestamptz not null default now(),
  add column if not exists updated_at timestamptz not null default now();

-- role 값 정리: 환경팀은 env 또는 environment 둘 다 허용
alter table public.app_users drop constraint if exists app_users_role_check;
alter table public.app_users add constraint app_users_role_check check (role in ('operator','lead','env','environment'));

insert into public.app_users (name, password, role) values
  ('최승민', '2529', 'operator'),
  ('백종빈', '0011', 'operator'),
  ('선우형', '2310', 'operator'),
  ('변대섭', '7592', 'operator'),
  ('김영상', 'loveuuj', 'lead')
on conflict (name) do update set
  password = excluded.password,
  role = excluded.role,
  updated_at = now();

create table if not exists public.daily_logs (
  log_date date primary key,
  data jsonb not null default '{}'::jsonb,
  saved_by text,
  saved_at timestamptz not null default now(),
  updated_at timestamptz not null default now()
);

alter table public.daily_logs
  add column if not exists data jsonb not null default '{}'::jsonb,
  add column if not exists saved_by text,
  add column if not exists saved_at timestamptz not null default now(),
  add column if not exists updated_at timestamptz not null default now();

create table if not exists public.notice (
  id integer primary key default 1 check (id = 1),
  text text not null default '',
  updated_by text,
  updated_at timestamptz not null default now()
);

alter table public.notice
  add column if not exists text text not null default '',
  add column if not exists updated_by text,
  add column if not exists updated_at timestamptz not null default now();

insert into public.notice (id, text) values (1, '') on conflict (id) do nothing;

alter table public.app_users enable row level security;
alter table public.daily_logs enable row level security;
alter table public.notice enable row level security;

grant usage on schema public to anon, authenticated;
grant select, insert, update, delete on public.app_users to anon, authenticated;
grant select, insert, update, delete on public.daily_logs to anon, authenticated;
grant select, insert, update, delete on public.notice to anon, authenticated;

drop policy if exists "allow anon read users" on public.app_users;
drop policy if exists "allow anon insert users" on public.app_users;
drop policy if exists "allow anon update users" on public.app_users;
drop policy if exists "allow anon all users" on public.app_users;
drop policy if exists "allow anon read logs" on public.daily_logs;
drop policy if exists "allow anon write logs" on public.daily_logs;
drop policy if exists "allow anon all logs" on public.daily_logs;
drop policy if exists "allow all" on public.daily_logs;
drop policy if exists "allow anon read notice" on public.notice;
drop policy if exists "allow anon write notice" on public.notice;
drop policy if exists "allow anon all notice" on public.notice;

create policy "allow anon all users" on public.app_users
for all to anon, authenticated
using (true) with check (true);

create policy "allow anon all logs" on public.daily_logs
for all to anon, authenticated
using (true) with check (true);

create policy "allow anon all notice" on public.notice
for all to anon, authenticated
using (true) with check (true);
