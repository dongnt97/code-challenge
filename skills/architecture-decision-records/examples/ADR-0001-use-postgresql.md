# ADR-0001: Use PostgreSQL as the primary datastore

- **Status:** Accepted
- **Date:** 2026-06-05
- **Deciders:** Tech Lead, Backend Team
- **Consulted / Informed:** Platform/DevOps, Product
- **Tags:** database, persistence, infrastructure

## Context

We are building a transactional web application that needs durable storage for
user accounts, orders, and billing data. Requirements:

- Strong consistency and ACID transactions for financial data.
- Relational data with clear foreign-key relationships and reporting needs.
- Moderate write volume now, with room to scale reads.
- The team is small and has more SQL than NoSQL operational experience.
- We want a mature, open-source option that all major cloud providers support
  as a managed service (to avoid heavy ops burden).

## Decision

We will use **PostgreSQL** (managed, e.g. cloud RDS/Cloud SQL equivalent) as the
primary system-of-record datastore for all transactional data. Application access
goes through a single connection-pooled client; schema changes are managed via
versioned migrations.

This decision covers the primary OLTP store. It does **not** cover caching
(future ADR) or analytics warehousing (future ADR).

## Consequences

### Positive

- ACID transactions and strong consistency out of the box.
- Rich SQL, JSONB for semi-structured data, and a large extension ecosystem.
- Available as a managed service on every major cloud — low ops overhead.
- Team can be productive immediately with existing SQL skills.

### Negative / Trade-offs

- Horizontal write scaling requires extra work (read replicas, partitioning, or
  sharding) if volume grows substantially.
- We must own schema migrations and connection-pool tuning.

### Follow-ups

- Add a migration tool and CI check.
- Define backup/restore and PITR policy with DevOps.
- Revisit read-replica strategy when read load grows.

## Alternatives Considered

### MySQL

- **Summary:** Mature relational database with managed offerings.
- **Pros:** Widely supported, well understood.
- **Cons:** Weaker support for advanced types/JSONB and some SQL features vs. Postgres.
- **Why rejected:** Postgres's feature set (JSONB, extensions, constraints) better
  fits our needs with comparable operational maturity.

### MongoDB (document store)

- **Summary:** Schema-flexible NoSQL document database.
- **Pros:** Flexible schema, easy horizontal scaling.
- **Cons:** Weaker multi-document transactional guarantees historically; relational
  reporting is harder; team has less operational experience.
- **Why rejected:** Our data is strongly relational and requires robust
  transactions for billing — a poor fit for a document model.

## References

- Relates to: future ADR on caching layer, future ADR on analytics warehouse.
- Design doc: <link>
- Issue/PR: <link>
