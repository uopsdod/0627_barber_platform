# 抽成制 AI 理髮師預約平台 — Project Guide

A milestone-based course project: build a **commission-based barber/stylist booking SaaS**. Customers pay to book haircuts / dye / perm services; the platform holds the money; at month-end an admin reconciles and **manually** pays each shop their **80%** share (the platform keeps **20%**).

This repo is structured like a **course playbook**: the `.claude/skills/` folder holds one build skill per milestone (plus `-checklist` and `-prerequisites` companions) and a set of best-practice rule skills. The skills walk a student through building the product end-to-end. (Modeled on the `claude-2-flight-price-notifier` course.)

## Stack

**Lovable (UI) → GitHub → Vercel (Next.js / Vite front-end) + Supabase (auth + data) + Stripe (Checkout + webhook) + AWS (Secrets Manager + Route 53).**

- **No EC2/Lambda worker** — all application logic lives in **Next.js API routes + Supabase**.
- Supabase holds **real application tables** — not auth-only. The canonical set is **9 tables + 2 views**: `profiles`, `platform_settings`, `barbers`, `services`, `bookable_slots`, `booking_slots`, `bookings`, `commission_rates`, `payouts` (+ the `owed_bookings` and `bookings_with_start` views). **No `transactions` table. No `payout_records` table.**
- **All money columns are integers in `platform_settings.currency`** (no `_twd` suffix): `price`, `gross`, `platform_cut`, `shop_cut`. `platform_settings` (single-row config) holds `currency`, `currency_minor_units` (TWD = 0 / zero-decimal; USD = 2), and `slot_minutes`.
- **One shop can run many barbers**; the payout bank account is on the shop (`profiles`). A shop has **many `payouts` over time** (`payouts.shop_id` is **not** unique) — the admin builds each payout as a **flexible batch** of hand-picked owed bookings and pays each shop separately.

### Where secrets live (two kinds, two homes)

- **App-runtime secrets → Vercel environment variables** (Production scope): `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `SUPABASE_SERVICE_ROLE_KEY`, `NEXT_PUBLIC_SUPABASE_URL` + publishable key. Read by Next.js API routes at request time.
- **Operational / developer secrets → AWS Secrets Manager** (`barber-project/*` namespace): the **GitHub PAT** (`barber-project/github`) and any API key used during local development.
- AWS is needed for **Route 53** (M3 DNS) regardless, so reusing the same account for Secrets Manager adds no new dependency. Supabase Vault was considered and rejected (see `aws-secrets-best-practice`).

## Roles

`customer` · `shop` · `admin` — a `role` flag on the `profiles` table (default `customer`).
- The sign-up page has a **Customer ↔ Shop tab** at sign-up (Customer → `customer`, Shop → `shop`).
- `admin` is **promoted manually** via a one-off Supabase migration (no public "sign up as admin"). Documented in `m2.1-buyer-to-admin-payments-prerequisites`.

## Milestone map

| Milestone | Skill folder | What it builds |
|---|---|---|
| **M0** | `m0-landing-page` | Hair-themed landing page (Novara-style) + role-tab auth; Lovable → GitHub → Vercel; Supabase auth + `profiles.role`; AWS Secrets Manager for the GitHub PAT. |
| **M1.1** | `m1.1-seller-setup` | Shop onboarding — create/manage **multiple barbers** + **sample hairstyle photo upload**, plus **shop-level payout (bank) settings** written to `profiles`; `platform_settings`/`barbers`/`services`/`bookable_slots`/`barber_photos` schema with RLS (`shop_id` indexed, not unique; `services.required_slots`, not `duration_min`) + a `barber-photos` Storage bucket, `/shop/bookings` schedule editor. |
| **M1.2** | `m1.2-buyer-setup` | Browse all barbers `/barbers`, barber detail `/barbers/[id]` with a **pop-up date/slot booking dialog**, `/bookings`. A booking spans **N = `service.required_slots`** consecutive slots held via the `booking_slots` join table; lifecycle is **3 states** — `pending_payment → paid`, or `→ cancelled` — on `bookings.status` (settlement state is **derived from `bookings.payout_id`**, not a booking status). `bookings` stores **no `start_slot_id`** — its slots (incl. the first) live only in `booking_slots`; start time = `MIN(starts_at)` over the join (the `bookings_with_start` view). **Slots have no status** — availability is the `booking_slots` anti-join, guarded by `UNIQUE(slot_id)` on `booking_slots` (free-on-cancel). M1.2 terminates at `pending_payment` (no payment yet). |
| **M2.1** | `m2.1-buyer-to-admin-payments` | Stripe Checkout (dynamic `price_data`, `unit_amount = price × 10^currency_minor_units`); webhook flips booking `pending_payment → paid` + stamps `paid_at` — **no split, no fee columns, no `transactions` row**. Step 2 adds only the versioned `commission_rates` table. Prereq does Stripe sandbox auth + admin promotion. |
| **M2.2** | `m2.2-admin-to-seller-payment` | `owed_bookings` view (the live owed pool: `paid` bookings with `payout_id` NULL, with the derived split) + a flexible per-shop `payouts` batch table (`payouts.shop_id` **not** unique — a shop has many payouts; `gross`/`platform_cut`/`shop_cut` + `shop_name` snapshots; bookings attributed to a shop via `bookings.service_id → services.barber_id → barbers.shop_id` — no `barber_id` on bookings). The split is **computed at payout-build time** from the picked bookings × `commission_rates` and snapshotted. The admin **builds a payout** from hand-picked owed bookings (one shop per batch) → stamps `bookings.payout_id`; a row-by-row **"Mark as transferred"** flips a payout `pending_transfer → transferred`; a `pending_transfer` payout can be **cancelled** (nulls its bookings' `payout_id` → back in the owed pool). `/admin/payouts` (flexible builder); `/shop/earnings` shows owed-vs-paid-out. |
| **M3** | `m3-domain` | Attach a custom domain to Vercel; enter the Vercel-provided DNS records into **AWS Route 53**; update the Stripe webhook URL. |
| **M4** *(egg unit, course 4-19 — not built yet)* | `m4-ai-autofill-barber` *(planned)* | **AI auto-writes the barber's `barbers.intro`** from their **featured `barber_photos`** (`is_featured=true`). A `/api/barbers/generate-bio` route sends the featured photos to a vision-capable Claude model (`claude-opus-4-8`); the barber reviews/edits the draft before saving. Anthropic API key stored as an operational secret (`barber-project/*`). Design deferred until M0–M3 are shipping. |

Best-practice rule skills (loaded alongside milestones): `stripe-best-practice`, `stripe-go-live`, `supabase-best-practice`, `lovable-best-practice`, `aws-secrets-best-practice`.

## Pages

| Page | Path | Role | Milestone |
|---|---|---|---|
| Landing | `/` | public | M0 |
| Sign-up / Sign-in (Customer↔Shop tab) | `/login` | public | M0 |
| Browse all barbers | `/barbers` | customer | M1.2 |
| Barber detail + book dialog | `/barbers/[id]` (`[id]` = uuid/int) | customer | M1.2 |
| Shop onboarding (manage multiple barbers + shop-level payout/bank settings) | onboarding flow | shop | M1.1 |
| Shop schedule management | `/shop/bookings` | shop | M1.1 |
| Shop earnings (owed vs paid-out) | `/shop/earnings` | shop | M2.2 |
| My bookings | `/bookings` | customer | M1.2 |
| Admin payouts (flexible builder) | `/admin/payouts` | admin | M2.2 |

*(`[id]` is a uuid/int barber id, so the **public** `/barbers` + `/barbers/[id]` browse routes coexist with the shop-management routes `/shop/bookings` + `/shop/earnings`.)*

## Commission

Platform **20%** / shop **80%**, stored as a **versioned `commission_rates` row** (default `0.20`, effective `2026-01-01`) — not a code constant. The split is **computed when the admin builds a payout** (M2.2) from the hand-picked owed bookings × the rate effective at build time, and **snapshotted onto the `payouts` row** (`gross`/`platform_cut`/`shop_cut`) so a later rate change can't alter a settled batch. The webhook records only `paid` + `paid_at` — it does not compute the split. A booking is "owed" while `status='paid'` and `payout_id IS NULL`; the admin **builds a flexible per-shop payout batch** from owed bookings (any dates / a partial month / a single late booking), which sets `bookings.payout_id` and creates a `pending_transfer` payout, then **marks it `transferred`** after the manual bank transfer (or **cancels** it before transfer, returning its bookings to the owed pool). Platform collects 100% into its own Stripe account (no Stripe Connect); admin pays each shop manually and records the transfer.

## Skill conventions

Mirror the flight-notifier course:
- YAML frontmatter: `name` + trigger-phrase-rich `description` (Chinese + English: "啟動 M0" / "start M0").
- `[[wiki-link]]` cross-references between skills.
- Build skills: `## What this skill does` · `## When to load this skill` · `## Execution mode` (Cowork vs CLI) · `## Architecture` · `## Conversational flow` (numbered `### Step N`, verbatim prompts in blockquotes) · `## Things to watch out for` · `## Expected duration` · `## Next step` (Chinese hand-off line) · `## Reference`.
- `-checklist` skills: Section A/B/C… with check IDs, a final reporting table with ✅/⚠️/❌, and a `**Verdict:**` block.
- `-prerequisites` skills: account setup / carryover check + one verified read.
- Best-practice skills: `### Rule N` blocks with `> **The rule:**` / **Why** / **How to apply**.

**Course-wide authoring rules (apply when writing/reviewing ANY skill):**
- **Bake the decision in — don't ask the student.** Surface only the genuinely **un-discoverable** choices (e.g. "which registered domain" in M3, "which email to promote to admin" in M2.1). **Pin everything else** as a fixed default with a one-line rationale: host style (`barber.<domain>`), table/column names, role values, currency handling (store whole units; TWD → Stripe ×100), redirect scope, subdomain-vs-apex, Next-vs-Vite. Every avoidable question is friction and a place to stall. When reviewing a skill, hunt for questions that could be defaults.
- **Vite SPA is the DEFAULT stack.** Lovable scaffolds a **Vite + React SPA** on Vercel serverless functions (no Next.js runtime, no `app/` router, no `middleware.ts`). Write the **Vite-SPA code as the primary copy-paste path**; demote Next.js App Router to a short *"if you scaffolded Next.js instead"* aside — never the reverse. (See [[stripe-best-practice]] Rule 2's Vite variant for the canonical patterns: `bodyParser:false` + raw-stream buffering, `.js` ESM import extension, the `vercel.json` `/((?!api/).*)` rewrite that must exempt `/api/`, a `RequireAdmin`/`RequireShop` route-guard instead of middleware.)
- **After every migration, regenerate `types.ts`.** Any build step that migrates ends with: `apply_migration` → `get_advisors` → `generate_typescript_types` → *then* write UI. ([[supabase-best-practice]] Rule 6.)
- **Verify live URLs the Cowork way.** Checklists/build steps that poke the deployed app: the sandbox `curl` is proxy-blocked (a `000/403` is NOT "the site is down") — use the URL-fetch MCP; check SPA deep links via root-200 + the `vercel.json` rewrite, not per-path fetches. ([[supabase-best-practice]] Rule 7.)
- **Source of truth = GitHub `main` + the Supabase project, not a local checkout.** Every milestone prereq opens by having the student `git pull` and confirm the migration list — a local `src/` can be commits behind while the DB/deploy are ahead. ([[supabase-best-practice]] watch-out #11.)
