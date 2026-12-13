# Asha Bani Dandiya Raas 2026

Web application and event operations platform built for Asha Bani Dandiya Raas 6.0, an annual Dandiya and Garba cultural event.

## Overview

The platform manages public event registration, ticket sales, exhibitor stall bookings, campus ambassador referrals, payment verification, SMS notifications, and gate check-ins from a single codebase.

### Core Features

- **Attendee Ticket Booking**: Multi-phase ticket pricing with separate lady and child passes, coupon code validation, physical voucher allocation, and downloadable QR passes.
- **Interactive Stall Booking**: Visual floor plan showing stall dimensions, section categories, live availability, and direct exhibitor booking with Razorpay checkout.
- **Extra Stall Team Members**: Paid add-on flow allowing confirmed exhibitors to register additional team members on their stall pass with SMS confirmation.
- **Campus Ambassador Program**: Public application flow, admin approval and tiered reward rules, referral link tracking, free ticket milestones, and a dedicated ambassador dashboard.
- **Payment Processing and Webhooks**: Razorpay checkout integration with client signature verification and a server-side webhook handler for `payment.captured` and `order.paid` events.
- **TextBee SMS and Message Templates**: Automated transactional SMS notifications through the TextBee Android gateway, backed by admin-editable SMS and WhatsApp message templates.
- **Gate Entry Verifier Portal**: Mobile-first QR scanner desk for security staff using `jsQR`, with duplicate check-in protection and live status feedback for both attendee tickets and exhibitor stall passes.
- **Admin Dashboard**: Protected console for managing ticket phases, ticket and stall bookings, coupons, ambassadors, stall inventory, voucher feeds, inquiries, gallery media, site settings, and verifier accounts.

## Tech Stack

- **Framework**: Next.js 16 (App Router)
- **Language**: TypeScript 7
- **UI**: React 19, Mantine 9 (`@mantine/core`, `@mantine/dates`, `@mantine/carousel`, `@mantine/modals`, `@mantine/notifications`), Tabler Icons
- **Database**: PostgreSQL with Prisma 6 ORM, plus a local JSON fallback store in `.data/` for standalone development
- **Payments**: Razorpay Node.js SDK
- **Pass and QR Generation**: `qrcode`, `jsqr`, `html2canvas`, `docxtemplater`, `pizzip`
- **Authentication**: JWT sessions stored in HTTP-only cookies with `bcryptjs` password hashing
- **SMS**: TextBee gateway API

## Project Structure

- `app/dandiyaraas/`: Public event landing page, ticket checkout, ticket pass view, and interactive stall booking flow
- `app/ambassador/`: Campus ambassador landing, application, login, and referral dashboard
- `app/verifier/`: Gate staff login and live QR scanner desk
- `app/admin/`: Admin login and management pages for bookings, stalls, ticket phases, coupons, ambassadors, vouchers, templates, media, users, and settings
- `app/api/`: Route handlers for auth, tickets, stalls, ambassadors, coupons, Razorpay webhooks, verifier scanning, and admin operations
- `components/`: Shared UI components including `InteractiveStallGrid`, `CustomerPassCard`, `ExhibitorPassCard`, `StallVoucherLiveFeed`, `Navbar`, and `Footer`
- `lib/`: Core server and client utilities including `db.ts`, `auth.ts`, `verifier-auth.ts`, `ambassador-auth.ts`, `razorpay.ts`, `sms.ts`, `qr-service.ts`, and `message-templates.ts`
- `prisma/`: PostgreSQL schema definition (`schema.prisma`)
- `scripts/`: Data migration script (`sync-data.mjs`) to sync local JSON fallback records into PostgreSQL
- `public/`: Static assets, favicons, manifest, and event gallery images
- `theme/`: Mantine theme configuration and color tokens

## Local Development Setup

### Prerequisites

- Node.js 18.18 or higher
- npm

### 1. Clone and install dependencies

```bash
git clone https://github.com/iamdevdiv/Asha-Bani-Dandiya-Raas-6.0.git
cd Asha-Bani-Dandiya-Raas-6.0
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and fill in your local values:

```bash
cp .env.example .env
```

At minimum, set `JWT_SECRET_KEY`, `DATABASE_URL` (if using PostgreSQL), `RAZORPAY_KEY_ID`, `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, `NEXT_PUBLIC_RAZORPAY_KEY_ID`, `DEFAULT_ADMIN_EMAIL`, `DEFAULT_ADMIN_PASSWORD`, and `TEXTBEE_API_KEY`.

### 3. Push database schema

If you are connecting to PostgreSQL:

```bash
npx prisma db push
```

If `DATABASE_URL` is omitted during local development, the app falls back to a local JSON store under `.data/`.

### 4. Start the development server

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

## Key Routes

- **Public Event Portal**: `/dandiyaraas`
- **Ticket Booking**: `/dandiyaraas/tickets/buy`
- **Stall Booking**: `/dandiyaraas/stall`
- **Ambassador Portal**: `/ambassador`
- **Gate Entry Verifier**: `/verifier/login`
- **Admin Dashboard**: `/admin/login`

## License

Created for the Asha Bani Dandiya Raas cultural event. All rights reserved.
