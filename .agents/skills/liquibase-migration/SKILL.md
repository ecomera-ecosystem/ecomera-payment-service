---
name: liquibase-migration
description: Create or review a PostgreSQL schema change for payment data managed by this service's Liquibase changelogs.
---

# Payment Liquibase workflow

1. Inspect the master changelog and nearby payment changesets for ordering, IDs, constraints, and rollback style.
2. Add a new uniquely identified changeset; never edit or repurpose an already-applied changeset.
3. Check payment/order relationships, provider identifiers, uniqueness, indexes, and existing data. Store only the sensitive data the domain requires and align constraints with service behavior.
4. Include a safe rollback when practical and identify irreversible or data-destructive changes.
5. Update related persistence tests and verify migration behavior against PostgreSQL when available. Run relevant tests and `./mvnw clean verify` (Windows: `./mvnw.cmd clean verify`).
