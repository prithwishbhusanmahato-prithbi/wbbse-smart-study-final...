# ক্লাউড প্রকাশ সেটআপ (Supabase) — একবারের কাজ

লক্ষ্য: অ্যাডমিন ফোনে ইমপোর্ট করে "ক্লাউডে প্রকাশ করো" চাপলেই সবার অ্যাপে (ইন্টারনেট থাকলে) নতুন কনটেন্ট আসবে।
**সৎ কথা:** এই কোড আমি আসল Supabase-এর সঙ্গে পরীক্ষা করিনি (নকল সার্ভারে করেছি)। প্রথমবার ধাপে ধাপে করো; আটকালে স্ক্রিনশট পাঠাও। Supabase-এর পর্দার নাম বদলাতে পারে।

## ধাপ ১: প্রজেক্ট বানাও
supabase.com → New project → নাম `wbbse-smart-study`, Database password (Generate করে কোথাও রেখে দাও), Region: South Asia (Mumbai) → Create new project। ২–৩ মিনিট অপেক্ষা।

## ধাপ ২: টেবিল ও নিরাপত্তা বানাও (SQL)
1. বাঁ মেনুতে **SQL Editor** → **New query**।
2. নিচের লেখা পুরোটা বসাও। **দুই জায়গায় `ADMIN_EMAIL`** আছে — দুটোই মুছে **তোমার অ্যাডমিন ইমেইল** (ধাপ ৩-এ যেটা বানাবে, ছোট হাতের অক্ষরে) লেখো।
3. **Run** চাপো। "Success" এলে হয়েছে।

```sql
create table if not exists public.wss_docs (
  id text primary key,
  data text not null
);
alter table public.wss_docs enable row level security;

grant usage on schema public to anon, authenticated;
grant select on public.wss_docs to anon, authenticated;
grant insert, update, delete on public.wss_docs to authenticated;

drop policy if exists "wss read" on public.wss_docs;
drop policy if exists "wss admin insert" on public.wss_docs;
drop policy if exists "wss admin update" on public.wss_docs;
drop policy if exists "wss admin delete" on public.wss_docs;

create policy "wss read" on public.wss_docs
  for select to anon, authenticated using (true);
create policy "wss admin insert" on public.wss_docs
  for insert to authenticated
  with check ((auth.jwt() ->> 'email') = 'ADMIN_EMAIL');
create policy "wss admin update" on public.wss_docs
  for update to authenticated
  using ((auth.jwt() ->> 'email') = 'ADMIN_EMAIL')
  with check ((auth.jwt() ->> 'email') = 'ADMIN_EMAIL');
create policy "wss admin delete" on public.wss_docs
  for delete to authenticated
  using ((auth.jwt() ->> 'email') = 'ADMIN_EMAIL');
```
মানে: **সবাই পড়তে পারবে (ছাত্ররা), লিখতে/মুছতে পারবে শুধু তোমার ইমেইলে সাইন-ইন করা ব্যক্তি।**

## ধাপ ৩: অ্যাডমিন অ্যাকাউন্ট বানাও
1. বাঁ মেনু **Authentication → Users → Add user → Create new user**।
2. ইমেইল (ধাপ ২-এর ইমেইলই) ও শক্ত পাসওয়ার্ড দাও। **Auto Confirm User** টিক দাও। (এই পাসওয়ার্ডই প্রকাশের সময় লাগবে; অ্যাপের অ্যাডমিন পাসওয়ার্ড থেকে আলাদা।)
3. **নিরাপত্তা:** Authentication → **Sign In / Providers** (বা Settings) → "Allow new users to sign up" **বন্ধ** করো, যাতে নতুন কেউ অ্যাকাউন্ট খুলতে না পারে। (খোলা থাকলেও লেখার অনুমতি শুধু তোমার ইমেইলের, তবু বন্ধ রাখা ভালো।)

## ধাপ ৪: Project URL ও API Key নাও
1. **Project Settings (⚙️) → API Keys** (বা Data API): **Project URL** কপি করো (`https://xxxx.supabase.co`)।
2. **Publishable key** (`sb_publishable_…`) অথবা পুরোনো ধরনের **anon public key** (`eyJ…`) কপি করো। **service_role / secret key কখনো অ্যাপে বসাবে না!**

## ধাপ ৫: অ্যাপে বসাও
1. অ্যাপ → আরও → অ্যাডমিন → **ব্যাকআপ ও রিস্টোর** → **"ক্লাউডে প্রকাশ"** কার্ড → **Supabase** চিপ (আগে থেকেই বাছা থাকে)।
2. Project URL, API Key, অ্যাডমিন ইমেইল বসাও → **সেটআপ সংরক্ষণ করো**।
3. **cloud.json বানাও** চাপো → ফাইল নামবে → GitHub-এ অ্যাপের রিপোজিটরিতে (মূল ফোল্ডারে) **ঠিক এই নামে একবার আপলোড** করো। এতে গোপন কিছু নেই (URL, প্রকাশ্য key, ইমেইল)।

## ধাপ ৬: প্রকাশ করো (প্রতিবার)
নোট/MCQ ইমপোর্ট শেষে ওই কার্ডে Supabase-এর অ্যাডমিন পাসওয়ার্ড লিখে **ক্লাউডে প্রকাশ করো** চাপো। "প্রকাশ হয়েছে" এলে হয়ে গেল। ছাত্ররা অ্যাপ খুললে বা আরও → **নতুন কনটেন্ট আনো** চাপলে নতুন কনটেন্ট পাবে।

## জানা সীমা
- যায়: ক্লাস (চালু/বন্ধ), বিষয়, অধ্যায়, নোট, MCQ, SAQ, Activity। যায় না: PDF, ছবি, বইয়ের AI ইনডেক্স, ছাত্রের অগ্রগতি।
- একটি অধ্যায়ের লেখা প্রায় ১ MB-এর কম হতে হবে।
- **ফ্রি প্রজেক্ট ঘুমিয়ে (pause) যেতে পারে:** Supabase-এর ফ্রি প্রজেক্ট প্রায় এক সপ্তাহ কোনো কাজ না হলে বন্ধ হয়ে যেতে পারে। তখন ছাত্রদের অ্যাপে আগে নামানো কনটেন্ট থাকে, কিন্তু নতুন কিছু আসে না। ড্যাশবোর্ডে গিয়ে **Restore** চাপলে আবার চালু হয়। (ছাত্রদের অ্যাপ খোলা কাজ হিসেবে গোনা হয় কিনা আমি নিশ্চিত নই।) ফ্রি সীমা Supabase-এর সাইটে দেখে নিও।
- অ্যাডমিন ফোনে নিজে নিজে হালনাগাদ হয় না (স্থানীয় সম্পাদনা না মোছার জন্য)।
- Supabase না বসালে `content.json` বা Firebase পদ্ধতি আগের মতোই চলে।

## সমস্যা হলে
- "ইমেইল বা পাসওয়ার্ড ভুল" → ধাপ ৩ মিলিয়ে দেখো।
- "ইমেইল নিশ্চিত নয়" → Users-এ ইউজারটি Confirm করো।
- "অনুমতি নেই" → ধাপ ২-এর SQL পুরোটা Run হয়েছে কিনা, `ADMIN_EMAIL` ঠিক বদলানো হয়েছে কিনা।
- "wss_docs টেবিল পাওয়া যায়নি" → ধাপ ২ করা হয়নি।
- "API key ভুল" → ধাপ ৪-এর key (secret নয়, publishable/anon)।
- "প্রজেক্ট বন্ধ" → Supabase ড্যাশবোর্ডে Restore।
