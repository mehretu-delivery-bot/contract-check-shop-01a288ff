# Spec Mold: Contract check shop (`contract-check-shop-01a288ff` v1.1.0)

- **Run ID:** `01a288ff-7cf9-73de-9019-45cdfa9c41d9`
- **Order ID:** `check-change-1`
- **Money Unit:** `cents`
- **Approval Channel:** `#approvals`
- **Approval Threshold (minor units):** `none`
- **Reply Signature:** `none`

## Change Summary

Added requirement to post all refunds to the #approvals channel. Maintained existing automated refund logic.

## Business Rules (Spec-as-Source)

### R1: Automated Refund Execution
- **Rule:** Refund the requested amount directly to the customer's original payment method without manual approval, provided the amount does not exceed the remaining paid balance.
- **Deterministic Logic:** if requested_amount <= payments_get(order_id).remaining then payments_refund(order_id, requested_amount)
- **Thresholds/Values:** cap: <= remaining paid
- **Source Citation:** sam Q1

### R2: Refund Notification `[DEFAULT]`
- **Rule:** Post every refund event to the #approvals channel.
- **Deterministic Logic:** teamchat_post(channel='#approvals', text='Refund processed: ' + order_id + ' amount: ' + amount)
- **Source Citation:** request_text
- **Default Rationale:** Notification format and content are inferred as standard operational practice for transparency.

## Delivery Kinds

- **`ticket.created`** (fields: ticket_id, order_id) — fetch ticket -> lookup order -> apply policy *(tools)*

## Webhooks & Async Events

- **`approval.decided`**: Execute or reject pending action once | Guard: Deduplicate on webhook-id and approval_id *(tools)*

## Explicit `[DEFAULT]` Decisions

- [DEFAULT] Refund notification channel set to #approvals as requested.

## Mold Diff vs. Previous Version

- **ADDED R2**: Post every refund event to the #approvals channel.
