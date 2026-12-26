# Ecomera Payment Service

## Project context

This Java 17 / Spring Boot 3.5.11 MVC service owns payment API and processing. It uses PostgreSQL/JPA and Liquibase, Spring Cloud OpenFeign for Order Service, Spring Kafka for notification event production, Stripe Java integration, Redis/cache dependencies, Config/Eureka/Vault integrations, Actuator, and Micrometer/Brave Zipkin tracing. Code is under `src/main/java/com/ecomera/payment` (`payment`, `client`, and `shared`). Configuration and changelogs are in `src/main/resources`; tests are under `src/test`.

The code declares external integrations; it does not guarantee Stripe, Kafka, PostgreSQL, Order Service, Redis, Config Server, Eureka, Vault, or Zipkin availability.

## Engineering conventions

- Preserve controller/service/repository/client boundaries and the existing payment gateway abstraction. Keep provider-specific Stripe behavior behind the payment gateway/service boundary.
- Treat Order Service and Kafka as external boundaries with explicit failure behavior. Preserve HTTP and event contracts; do not assume that producing an event means it was consumed.
- Keep request/response DTOs separate from entities. Validate inputs and preserve established exception/status conventions.
- Use Liquibase for schema changes, adding a new changeset only. Never edit a changeset that may have been applied.
- Never expose or log Stripe secrets, payment credentials, raw sensitive provider responses, or unnecessary card/customer data. Avoid unrelated refactoring and unnecessary dependencies.

## Testing and workflow

- Tests use JUnit 5/Spring Boot support and H2. Use the existing mock gateway and controlled Feign/Kafka collaborators for deterministic unit and boundary tests.
- Cover payment status transitions, provider declines/errors, invalid input, order lookup failures, event behavior, and persistence constraints relevant to the change.
- Inspect payment, Stripe adapter, Feign, event, migration, and test conventions before editing. Run relevant tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`); report actual results.
- Do not commit, push, merge, or deploy without explicit authorization.

## Definition of Done

- Payment behavior meets acceptance criteria and preserves existing order, provider, API, and event contracts.
- Relevant success and failure paths are tested and verification results are reported.
- Schema changes use new Liquibase changesets; applied changesets remain untouched.
- Security review finds no exposed payment secrets or sensitive customer data in the diff.
