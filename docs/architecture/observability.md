# Observability

## Цель

Система должна обеспечивать полную наблюдаемость всех бизнес-процессов и технических компонентов.

Наблюдаемость строится на трех столпах:

- Metrics
- Logs
- Traces

---

# Архитектура

```mermaid
flowchart LR

    Gateway

    PaymentService

    RoutingService

    SettlementService

    LedgerService

    Prometheus

    Loki

    Tempo

    Grafana

    Gateway --> Prometheus
    PaymentService --> Prometheus
    RoutingService --> Prometheus
    SettlementService --> Prometheus
    LedgerService --> Prometheus

    Gateway --> Loki
    PaymentService --> Loki
    RoutingService --> Loki
    SettlementService --> Loki
    LedgerService --> Loki

    Gateway --> Tempo
    PaymentService --> Tempo
    RoutingService --> Tempo
    SettlementService --> Tempo
    LedgerService --> Tempo

    Prometheus --> Grafana
    Loki --> Grafana
    Tempo --> Grafana
```

---

# Monitoring Stack

## Metrics

Используются:

- Micrometer
- Prometheus
- Grafana

Каждый сервис публикует метрики через:

/actuator/prometheus

---

## Logging

Используются:

- Structured JSON Logging
- Loki

Каждый лог обязан содержать:

- timestamp
- trace_id
- span_id
- service_name
- payment_id (если есть)

---

## Distributed Tracing

Используются:

- OpenTelemetry
- Tempo

Каждый запрос обязан иметь:

- trace_id
- span_id

---

# Gateway Metrics

- http_requests_total
- http_request_duration
- http_response_status

---

# Payment Metrics

- payments_received_total
- payments_completed_total
- payments_failed_total
- payment_processing_duration

---

# Kafka Metrics

Producer:

- kafka_producer_records_sent_total
- kafka_producer_errors_total

Consumer:

- kafka_consumer_records_total
- kafka_consumer_lag
- kafka_consumer_errors_total

---

# Settlement Metrics

- settlement_started_total
- settlement_completed_total
- settlement_failed_total
- settlement_duration

---

# Ledger Metrics

- ledger_entries_created_total
- ledger_write_duration
- ledger_errors_total

---

# SLA Dashboards

Обязательные Dashboard:

- Platform Overview
- Payments Overview
- Kafka Overview
- Settlement Overview
- Ledger Overview