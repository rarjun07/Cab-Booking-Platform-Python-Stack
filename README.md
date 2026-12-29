# Cab Booking Platform

An internship project based on the mentor's **Cab Booking Platform - Python Stack** guide.

## Agreed stack

- Backend: Python with FastAPI.
- Database: PostgreSQL; add PostGIS for the guide's location queries.
- Frontend: React. The guide lists Next.js as optional, so Next.js is not required for this project.
- Authentication: custom FastAPI + PostgreSQL, with Argon2 password hashes and signed HTTP-only session cookies, as chosen by the user instead of Clerk/Supabase Auth.
- Routing: OSRM with OpenStreetMap data, the user's free alternative to Google Maps.
- Realtime: FastAPI WebSockets backed by Redis Pub/Sub.
- Payments: Stripe sandbox integration is in progress; real provider verification remains pending.
- Background jobs: Celery with the existing Redis broker; SMTP receipt delivery can be tested with a local mail catcher.
- Docker: Day 14 adds an isolated local Compose setup; see [Docker and deployment](docs/DEPLOYMENT.md) for commands and current verification limits.

## How we will work

Work through one project day at a time. For each day:

1. Explain the goal and the code being added.
2. Implement only the current day's scope.
3. Run relevant checks and demonstrate the result.
4. Review the changes and update the progress log.
5. Commit the day's work and push it to the user's GitHub repository.
6. Verify the pushed commit before starting the next day.

The GitHub repository is [rarjun07/Cab-Booking-Platform-Python-Stack](https://github.com/rarjun07/Cab-Booking-Platform-Python-Stack). GitHub access is verified, and the local Git remote `origin` points to this repository.

Learning preference: step-by-step guidance with explanations.

## Project documents

- [14-day roadmap](docs/ROADMAP.md)
- [Progress and Git checkpoints](docs/PROGRESS.md)
- [Backend setup and code explanation](backend/README.md)
- [Frontend setup and code explanation](frontend/README.md)
- [Authentication setup and walkthrough](docs/AUTHENTICATION.md)
- [Database models, PostGIS, and migrations](docs/DATABASE.md)
- [Fare estimates and ride requests](docs/RIDE_BOOKING.md)
- [Driver dashboard and nearby matching](docs/RIDE_MATCHING.md)
- [Live ride and location updates](docs/LIVE_UPDATES.md)
- [Stripe test-payment setup and verification](docs/PAYMENTS.md)
- [First-week tests and manual checklist](docs/TESTING.md)
- [Ride history, PDF receipts, and local receipt email](docs/HISTORY_RECEIPTS.md)
- [Ratings and reviews](docs/REVIEWS.md)
- [Promo codes and test-wallet top-ups](docs/PROMOS_WALLET.md)
- [UI polish, keyboard access and responsive layout](docs/UI_POLISH.md)
- [Request protection and query performance](docs/SECURITY_PERFORMANCE.md)
- [Multiple-account API journeys and regressions](docs/END_TO_END_TESTING.md)
- [Docker startup and deployment follow-ups](docs/DEPLOYMENT.md)

## Current state

Days 1-7 code checkpoints are pushed and verified. The user explicitly deferred Day 6 Stripe setup, a real test transaction, Stripe-delivered webhooks, and rendered checkout verification on 2026-10-18; payment-provider calls in automated tests use a controlled double.

Day 8 history/PDF/Celery email and Day 9 ratings/reviews code checkpoints are pushed and verified. Email is disabled by default with a free local-catcher setup in its walkthrough.

Day 10 adds server-priced promo discounts before invoice creation, discount snapshots in trip PDFs, and rider test-wallet top-ups with durable retries, an atomic credit ledger and private live refresh. The schema is at `0008_promos_wallet`; no new dependency or secret is needed beyond the existing optional Stripe configuration. All 230 backend tests, the React build, dependency and schema checks passed at that checkpoint. Day 10 implementation commit `561181c` is pushed and verified against GitHub. Browser interaction and earlier manual UI follow-ups remain unverified; actual Stripe ride/top-up verification remains deferred.

Day 11 implementation adds role-aware navigation and copy, a responsive booking/wallet layout, consistent controls, keyboard focus after account actions, unique repeated payment-panel labels and accessible history disclosures. Nine focused React component/accessibility checks and the production build passed. Implementation commit `a8bf1f8` is pushed and verified against GitHub. Actual browser/mobile/zoom/screen-reader checks remain pending; the user requested continuation after the reminder. No visual or WCAG conformance pass is claimed.

Day 12 adds atomic Redis quotas, bounded request bodies, explicit credentialed CORS, stricter inputs, targeted indexes and fewer driver-offer coordinate queries. Implementation commit `713017c` is pushed and verified against GitHub. Redis is required for protected API requests; use the documented `--no-proxy-headers` startup flag.

Day 13 adds real local HTTP/WebSocket multi-account journeys, competing assignments, receipt-worker/SMTP delivery, private payment/review/wallet checks and two React booking-recovery tests. It also fixes the estimate-specific Redis quota to cover the actual GET endpoint. All 268 backend tests, 11 React checks, the build and dependency/schema checks passed; the schema remains `0009_query_indexes`. Implementation commit `97a992e` is pushed and verified against GitHub. Manual UI and actual Stripe-provider checks remain pending.

Day 14 adds Dockerfiles, separate local Compose services, safe configuration generation and a container smoke script. Runtime/online verification status is recorded in [the progress log](docs/PROGRESS.md). No public hosting destination is configured.

## Application Screenshots

Screenshots captured from the locally running application, showing authentication and the driver and rider workspaces. These views include empty histories and disabled test top-ups where setup is still pending.

### Authentication

The sign-in form and account registration form, including the rider/driver role selector.

![Login form](docs/screenshots/login.png)

![Registration form](docs/screenshots/register.png)

### Driver Dashboard

The driver workspace with vehicle setup, offline availability status and the nearby-request panel.

![Driver dashboard](docs/screenshots/driver-dashboard.png)

### Driver Account and Profile

The driver account menu and profile form for display name, optional phone number and profile picture URL.

![Driver account menu](docs/screenshots/driver-account-menu.png)

![Driver profile](docs/screenshots/driver-profile.png)

### Driver Ride History

The driver's history view, shown with no past trips or ratings and email delivery awaiting setup.

![Driver ride history](docs/screenshots/driver-ride-history.png)

### Rider Booking

The rider booking form with pickup/destination coordinates, fare-estimate controls and the journey map.

![Rider booking](docs/screenshots/rider-booking.png)

### Rider Wallet

The test-wallet view shows a zero balance and top-up controls disabled while Stripe configuration is pending.

![Rider wallet](docs/screenshots/rider-wallet.png)

### Rider Account and Profile

The rider account menu with profile, trips and wallet shortcuts, followed by the account profile form.

![Rider account menu](docs/screenshots/rider-account-menu.png)

![Rider profile](docs/screenshots/rider-profile.png)

### Rider Ride History

The rider's history view, shown with no past trips or ratings and email delivery awaiting setup.

![Rider ride history](docs/screenshots/rider-ride-history.png)
