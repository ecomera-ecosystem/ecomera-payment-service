---
name: integration-testing
description: Test payment behavior involving Spring MVC, JPA/H2, Liquibase, Stripe gateway boundaries, Order Feign calls, or Kafka production.
---

# Payment integration testing

1. Follow existing JUnit 5/Spring Boot test patterns. Use the mock payment gateway or controlled provider responses instead of real Stripe credentials.
2. Control Feign and Kafka collaborators; avoid dependence on live Order Service or brokers in ordinary tests.
3. Cover approved/declined/error outcomes, invalid transitions, missing orders, persistence failures, and event payload/send behavior as relevant.
4. Keep secrets out of fixtures and logs. Verify PostgreSQL-specific behavior with PostgreSQL when available, as H2 is not equivalent.
5. Run targeted tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`); report external-environment limits.
