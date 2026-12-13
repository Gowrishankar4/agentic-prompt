# Spec: Customer refund request
Format: ASD-STE100 Simplified Technical English
Type: technical · feature. Status: APPROVED 2026-12-13 (product lead)

## Context
Customers cannot ask for a refund in the app. They send an email to support. Support types each request into the admin panel by hand. The order page is `app/orders/[id]/page.tsx`.

## Task
Add a refund request flow to the order page.

## Requirements
- R1 — The order page shows a Refund button for delivered orders that are 30 days old or less.
- R2 — The customer selects one or more items and one reason from a list.
- R3 — The app sends the request to the support queue and shows the status on the order page.

## Constraints
- Use the existing payment gateway. Do not change it.
- Do not show card numbers on the request screen.

## Acceptance criteria
- AC1 (covers R1) — Open an order that is 31 days old. Make sure that the Refund button is not shown.
- AC2 (covers R2) — Select two items and a reason. Make sure that the request shows the two items and the reason.
- AC3 (covers R3) — Send a request. Make sure that it is in the support queue and the order page shows "Requested".

## Out of scope
- Automatic payment of refunds.

## References
- `app/orders/[id]/page.tsx`
- `lib/support/queue.ts`

## Output
A pull request with the code changes and tests.

## Assumptions
- One request for each order. The customer cannot send a second request.

## Open questions
- None.
