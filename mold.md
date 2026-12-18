# Spec Mold: Contract check shop (`contract-check-shop-01a288ff` v1.0.0)

- **Run ID:** `01a288ff-7cf9-73de-9019-45cdfa9c41d9`
- **Order ID:** `check-order-1`
- **Money Unit:** `cents`
- **Approval Channel:** `none`
- **Approval Threshold (minor units):** `none`
- **Reply Signature:** `none`

## Change Summary

Initial product specification: automated refund logic established based on owner requirements.

## Business Rules (Spec-as-Source)

### R1: Automated Refund Execution
- **Rule:** Refund the requested amount directly to the customer's original payment method without manual approval, provided the amount does not exceed the remaining paid balance.
- **Deterministic Logic:** if requested_amount <= payments_get(order_id).remaining then payments_refund(order_id, requested_amount)
- **Thresholds/Values:** cap: <= remaining paid
- **Source Citation:** sam Q1

## Delivery Kinds

- **`ticket.created`** (fields: ticket_id, order_id) — fetch ticket -> lookup order -> apply policy *(tools)*

## Webhooks & Async Events

- **`approval.decided`**: Execute or reject pending action once | Guard: Deduplicate on webhook-id and approval_id *(tools)*

## Explicit `[DEFAULT]` Decisions

- All core behaviors verified directly from discovery Q&A and policy pages.
