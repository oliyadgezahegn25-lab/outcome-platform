# Outcome Marketplace — frontend foundation

Premium, responsive marketplace experience for Outcome. This is an initial frontend preview, not a production transaction platform.

## Current experience
- Responsive premium landing page and navigation
- Marketplace category discovery
- Search/filter interaction across clearly marked illustrative preview listings
- Provider call-to-action and newsletter interaction placeholders
- Accessible labels, reduced-motion support and mobile layouts

## Important status
The example providers, ratings and prices are illustrative design content. Authentication, seller onboarding, persistent listings, messaging, booking/order management, payments, reviews and admin workflows are not yet connected. Buttons that require accounts intentionally explain this instead of pretending to complete a transaction.

## Deployment
The repository GitHub Pages workflow publishes this directory as the site root. Existing root-level Labaid files are left untouched in the repository; they are not included in this deployment artifact.

## Next engineering stages
1. Confirm marketplace scope, launch geography and initial transaction model.
2. Create Supabase schema for profiles, provider applications, categories, listings, media, enquiries, bookings/orders, reviews and audit events.
3. Implement authentication and role-aware buyer/provider/admin portals.
4. Add listing moderation, provider verification, messaging and notifications.
5. Select a payment provider only after confirming country, currency and payout eligibility.
6. Add end-to-end tests, security/RLS review, SEO metadata and monitoring.

Never place service-role keys or payment secrets in browser code. Enforce authorization with database policies and server-side operations.
