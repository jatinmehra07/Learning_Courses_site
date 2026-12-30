# Learning Courses Platform (MasterClass)

A full-stack project-based online learning marketplace featuring **Stripe** checkout & Pro plans, real-time **Convex** data, **Clerk** authentication, **Resend** transactional emails, and **Upstash Redis** rate limiting.

**Live Demo:** [learning-courses-site-r1o4.vercel.app](https://learning-courses-site-r1o4.vercel.app)

![MasterClass Live Preview](./docs/preview.png)

## Key Features

- **Payments & Subscriptions:** End-to-end **Stripe** integration with Svix/webhook verification.
- **Real-Time Backend:** Course catalog, enrollments, and progress backed by **Convex** (seed data in `courseData.json` and `sampleData.jsonl`).
- **Authentication:** User lifecycle and protected routes via **Clerk**.
- **Email Workflows:** Styled React Email templates delivered via **Resend**.
- **API Protection:** Distributed rate limiting powered by **Upstash Redis** (`@upstash/ratelimit`).
- **Polished UI:** Built with shadcn/ui, Radix primitives, Tailwind CSS, `next-themes`, and Sonner notifications.

## Tech Stack

- **Framework:** Next.js 14 (App Router), React 18, TypeScript
- **Backend & Storage:** Convex, Upstash Redis
- **Payments, Auth & Email:** Stripe, Clerk, Resend, React Email, Svix
- **UI:** Tailwind CSS, shadcn/ui, Geist Font, Lucide Icons

## Getting Started

```bash
npm install
npx convex dev   # in a separate terminal
npm run dev
```

Configure Clerk, Convex, Stripe, Resend, and Upstash Redis credentials in `.env.local`.

### Email Template Preview

```bash
npm run email:dev
```
