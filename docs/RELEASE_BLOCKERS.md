# Release blockers

## Booking concurrency
`src/lib/db.ts` creates the PostgreSQL `bookings_no_overlap` exclusion constraint for non-cancelled bookings. Its SQL adds a fixed 15-minute buffer, while availability uses the configurable `bufferMinutes` setting in `src/lib/site.ts`. Align these values and test the constraint against existing data and simultaneous booking requests before production.

## Storage
Production requires `DATABASE_URL`; verify persistence after cold starts and redeploys. The serverless fallback is now disabled.

## Administration
Review authorization on every admin endpoint, session expiry, cookie flags, rate limits and CSRF protections. Test unauthorized mutations.

## Evidence
Require CI, booking integration tests, owner-approved copy and imagery, accessibility checks, deployment verification and rollback documentation. Do not claim verified concurrency behavior until the database constraint and configured buffer have been tested together.
