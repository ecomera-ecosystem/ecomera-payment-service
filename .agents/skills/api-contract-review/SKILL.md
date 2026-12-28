---
name: api-contract-review
description: Review payment REST, Order Feign, or notification event contracts, including DTOs, validation, statuses, errors, and compatibility.
---

# Payment contract review

1. Inspect the payment controller/DTOs, Order Feign interface, and event producer/consumer definitions affected by the change.
2. Verify methods, paths, fields, validation, authorization, status/error shape, payment-state meaning, topic, and payload expectations.
3. Assess compatibility for clients and downstream services; identify coordinated changes for a breaking API or event update.
4. Ensure public responses and logs do not expose provider credentials, card details, or raw sensitive provider payloads. Add contract tests for expected success and failure cases.
