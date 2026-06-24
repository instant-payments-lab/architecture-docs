# ADR-001

## Title

Architecture Principles

## Status

Accepted

## Context

Необходимо определить базовые архитектурные принципы платформы.

## Decision

Платформа строится на следующих принципах:

- Domain Driven Design
- Event Driven Architecture
- Kafka
- PostgreSQL
- OAuth2/OIDC
- OpenTelemetry
- Immutable Ledger
- Idempotent Processing

## Consequences

Все сервисы обязаны следовать данным принципам.