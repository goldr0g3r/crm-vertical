# crm-vertical

Industry-specific CRM with vertical-tailored fields, WhatsApp 2-way inbox as the primary channel, and PDF quote generation. One vertical per deployment (interior designers / immigration / car dealerships / IVF clinics). India-first, free-tier-first, mobile-and-web.

> **Status**: Phase 0 - scaffolding + parent plan stub authored. Phases 1+ pending implementation. See [`.cursor/plans/`](.cursor/plans/) for the roadmap.

## What this is

A reference-implementation freelance project: Vertical CRM Platform. Architectural template = [LotusGift v2](https://github.com/goldr0g3r/lotusgift) (corporate gifting reference build) and [restaurant-ordering](https://github.com/goldr0g3r/restaurant-ordering) (greenfield reference build): modular-monolith NestJS + Next.js + Expo, Zod-first APIs, Better-Auth, transport-agnostic Outbox event bus, tier-gated test coverage, WCAG 2.2 AA, free-tier-first hosting.

## Who it's for

Sales reps in vertical niches (interior design, immigration consultancy, car dealerships, IVF clinics, jewelry showrooms); their managers tracking pipeline + activities; clients receiving PDF quotes + signing via DocuSign-equivalent.

## Domain

vertical SaaS for niche B2B sales teams; one industry per deployment

## Tech stack baseline (verified 2026-05-13 in restaurant-ordering/docs/research/phase-0-rules.md)

- **Backend**: NestJS 11 (modular monolith) + nestjs-zod 5.3 + Mongoose 9.6 + Better-Auth >=1.5 + Kubb 3.
- **Web**: Next.js 16.2 + React + CSS Modules + Sass + Radix Primitives + TanStack Query v5.
- **Mobile**: Expo for sales-rep + manager apps (lead capture from anywhere; quick activity log; WhatsApp inbox).
- **Data**: MongoDB Atlas M0 (Mumbai, 3 Atlas Search indexes) + Upstash Redis Free (256MB / 500K cmds/mo) + Cloudflare R2 (10 GB-mo + free egress).
- **Payments**: Razorpay (UPI / cards / Route) - for monetary flows.
- **Notifications**: Resend + MSG91 + WhatsApp Cloud (Meta).
- **Observability**: Sentry + Grafana Cloud + PostHog Cloud EU.
- **Hosting**: Oracle Always Free A1.Flex (Mumbai) + Vercel Hobby + Expo EAS.

### Project-specific deltas

- **Vertical-tailored schema** (interior designer: floor-area, BHK, budget, style; immigration: country, visa-type, IELTS score).
- **WhatsApp 2-way inbox** as the primary channel (NOT email, which Indian customers ignore).
- **PDF quote generator** with vertical-tailored template.
- **e-Sign integration** (Aadhaar e-Sign / DocuSign equivalent).
- **Per-vertical pipeline stages** (interior: brief -> mood-board -> proposal -> signed -> in-prod -> handover).

Full per-phase detail in the parent plan.

## Quick start (after Phase 0 scaffolding lands)

```bash
pnpm install
docker compose -f infrastructure/docker/docker-compose.yml up -d
pnpm dev
pnpm test
pnpm e2e
```

## Plan + research

- Parent plan: [`.cursor/plans/crm_vertical_architecture_3b7e1d9a.plan.md`](.cursor/plans/)
- Research notes: [`docs/research/`](docs/research/) (Phase 0 stub - inherits from restaurant-ordering's deep research)
- Sibling templates: [LotusGift v2](https://github.com/goldr0g3r/lotusgift) + [restaurant-ordering](https://github.com/goldr0g3r/restaurant-ordering) (full deep research)

## Contributing

Workflow follows the LotusGift v2 sub-plan + status-sync convention:
1. Draft sub-plan in `.cursor/plans/<todo-id>_*.plan.md`.
2. Deep research -> `docs/research/phase-<N>-*.md` with retrieval-dated citations.
3. Implementation PR following the parent plan's phase order.
4. Phase-acceptance PR closes the phase.

## License

MIT (pending - to be added in Phase 0 PR-3).