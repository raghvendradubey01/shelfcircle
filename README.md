# ShelfCircle

**One Book. Many Readers. Endless Knowledge.**

ShelfCircle is a pan-India, community-powered marketplace for circulating pre-loved books. Readers can **borrow, rent, exchange, buy, sell, or donate** books.

## Product principles
- Borrowing and exchange are the core differentiators.
- Buying, selling, renting, and donating support a circular book economy.
- Free registration and free book listings; optional paid services may be introduced later.
- Trust-first handovers, transparent logistics, and privacy-conscious profiles.

## Current MVP foundation
- Responsive Next.js landing page with product positioning and sample book cards.
- TypeScript, Tailwind CSS, and Lucide icons configured.
- Supabase/PostgreSQL schema for profiles, listings, images, requests, and reviews.
- Environment variable template for future Supabase integration.

**Important:** Sample books are illustrative UI content, not live listings. Authentication, live database reads/writes, image uploads, request workflows, payments, shipping, and moderation are not yet connected.

## Stack
- Next.js App Router + TypeScript
- Tailwind CSS
- Supabase (planned: Auth, Postgres, Storage)
- Vercel (deployment target)

## Run locally
1. Install Node.js 20.9+.
2. Install dependencies: `npm install`.
3. Copy `.env.example` to `.env.local`.
4. Add your Supabase project URL and anon key when a Supabase project is configured.
5. Start development: `npm run dev`.
6. Open http://localhost:3000.

## Database setup
Review `supabase/schema.sql`, create a Supabase project, then run the SQL in the Supabase SQL Editor. Review policies before production use; add stricter participant/owner transition rules and operational safeguards before enabling real transactions.

## Roadmap
1. Live discovery, search, filters, and book listing form.
2. Supabase authentication, profiles, and image uploads.
3. Borrow/rent/exchange/buy/donate request and acceptance workflows.
4. Return confirmation, reviews, notifications, dispute reporting, and moderation.
5. Payments/deposits and courier integration after policies and compliance review.

## Safety and logistics
- Never expose a member's home address publicly.
- Encourage public handover points for local exchanges.
- Show shipping costs and return deadlines before confirmation.
- Publish clear damage, loss, cancellation, and dispute rules before real transactions.

## Brand
Forest green + warm cream, clean editorial typography, and mobile-first book discovery.
