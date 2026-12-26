---
name: microservice-code-review
description: Review payment changes for financial-state consistency, security, Stripe and service contracts, persistence, and regression risks.
---

# Payment service code review

Review the diff and report actionable findings by severity; do not rewrite code unless asked.

- Check payment state transitions, idempotency assumptions, transaction boundaries, and provider gateway separation.
- Check Stripe secret handling, request validation, authorization, sensitive logging, and data minimization.
- Check Order Feign and Kafka event contracts, failure mapping, and compatibility.
- Check Liquibase constraints and ensure existing changesets were not edited.
- Check tests cover provider decline/error, missing order, event outcome, and relevant persistence failures.
