---
name: spring-boot-feature
description: Implement or extend payment behavior involving the REST API, payment service, Stripe/mock gateway, Order Feign client, or notification events.
---

# Payment feature workflow

1. Trace the use case through controller/DTOs, `PaymentService`, gateway abstraction and Stripe/mock implementations, Order client, event producer, repositories, and tests.
2. Define HTTP and event contracts and status transitions first. Preserve existing compatibility unless explicitly changed.
3. Keep provider-specific operations behind the gateway boundary. Treat Stripe, Order Service, and Kafka failures as external boundary outcomes; never log credentials or raw payment secrets.
4. Add tests for success, decline/provider failure, invalid status transitions, missing orders, and event/persistence behavior as relevant.
5. Run targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`). Report actual results.
