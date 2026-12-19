# Observability Strategy — Africa Delivery

> Task 3. Четыре золотых сигнала, метрики, логи, трейсы, инструменты, связь с SLI.
> Источники: `nfr-registry.md`, `slo/*.md`, `adr-002-caching-strategy.md`, Артефакт 5.

## Assumptions

- **MVP:** OpenTelemetry, Prometheus, Grafana, Loki, Tempo/Jaeger.
- **Managed-сервисы** в пределах $5k/мес; self-hosted — только если дешевле.
- **SLI** считаются из тех же метрик, что и алерты.
- **SLO по сервисам**; агрегированный dashboard — для CEO/инвестора.
- **Инцидент** — превышение error budget, деградация p99 > 2x SLO, партнёрский сбой > 5 мин.

## Четыре золотых сигнала

| Сигнал         | Что измеряем | Метрики                                                 | SLI                                                                | Инструмент                 |
|----------------|--------------|---------------------------------------------------------|--------------------------------------------------------------------|----------------------------|
| **Latency**    | Время ответа | `http_request_duration_seconds` histogram; p50/p95/p99  | Catalog p99 < 500 ms; Payments p99 < 5 s; Notifications p95 < 60 s | Prometheus + Grafana       |
| **Traffic**    | Нагрузка     | `http_requests_total`; RPS; queue depth                 | RPS, error rate                                                    | Prometheus                 |
| **Errors**     | Ошибки       | `http_requests_total{code=~"5.."}`; partner errors; DLQ | Availability; success rate                                         | Prometheus                 |
| **Saturation** | Насыщение    | CPU, memory, DB connections, queue lag, cache hit ratio | Resource utilization < 80%; queue lag < 5 мин                      | Prometheus + node exporter |

## Метрики по сервисам

### Catalog

- `catalog_requests_total{code}` — traffic/errors.
- `catalog_request_duration_seconds` — latency.
- `catalog_cache_hit_ratio` — saturation.
- `catalog_db_connections` — saturation.

### Payments

- `payments_requests_total{code,provider}` — traffic/errors.
- `payments_duration_seconds` — latency.
- `payments_success_rate` — SLI.
- `payments_partner_errors_total{provider}` — errors.
- `payments_reconciliation_lag_seconds` — saturation.

### Notifications

- `notifications_requests_total{channel,code}` — traffic/errors.
- `notifications_delivery_seconds` — latency.
- `notifications_delivery_success_total{channel}` — SLI.
- `notifications_queue_lag_seconds` — saturation.

## Логи

- **Формат:** structured JSON; correlation_id / trace_id; service; level; timestamp; user_id (masked); order_id.
- **Хранение:** Loki; retention 30 дней (MVP); 90 дней — post-MVP.
- **Уровни:** ERROR/WARN — алерты; INFO — аудит; DEBUG — только в dev.
- **PII:** маскирование; NDPR/POPIA/KICA.
- **Аудит:** отдельный immutable bucket для regulatory audit (Кейптаун).

## Распределённая трассировка

- **OpenTelemetry SDK** во всех сервисах; OTLP → Collector → Tempo/Jaeger.
- **Span:** HTTP, DB, Redis, queue, партнёрские вызовы.
- **Trace ID** в логах и ответах (header `X-Trace-Id`).
- **Sampling:** 100% errors; 10% success (MVP); 100% — при инциденте.
- **Партнёры:** trace context propagation, где поддерживается; иначе — correlation_id.

## Инструменты

| Слой         | Инструмент       | Назначение                 |
|--------------|------------------|----------------------------|
| SDK          | OpenTelemetry    | Метрики, логи, трейсы      |
| Collector    | OTel Collector   | Приём, обработка, экспорт  |
| Метрики      | Prometheus       | Сбор, хранение, алерты     |
| Визуализация | Grafana          | Dashboard, SLO, алерты     |
| Логи         | Loki             | Централизованные логи      |
| Трейсы       | Tempo / Jaeger   | Распределённая трассировка |
| Алерты       | Alertmanager     | Маршрутизация, on-call     |
| Синтетика    | Synthetic checks | Доступность извне          |

## Связь метрик с SLI

| SLI                        | Метрика                                | Формула                         | SLO      | Алерт                   |
|----------------------------|----------------------------------------|---------------------------------|----------|-------------------------|
| Catalog availability       | `catalog_requests_total`               | `1 - sum(5xx)/sum(all)`         | 99,9%    | Burn rate > 14,4x (1 ч) |
| Catalog p99                | `catalog_request_duration_seconds`     | `histogram_quantile(0.99, ...)` | < 500 ms | Burn rate > 14,4x (1 ч) |
| Payments availability      | `payments_requests_total`              | `1 - sum(5xx)/sum(all)`         | 99,95%   | Burn rate > 14,4x (1 ч) |
| Payments success           | `payments_success_rate`                | `success/valid_attempts`        | 99,5%    | Burn rate > 10x (1 ч)   |
| Notifications availability | `notifications_requests_total`         | `1 - sum(5xx)/sum(all)`         | 99,9%    | Burn rate > 14,4x (1 ч) |
| Notifications delivery     | `notifications_delivery_success_total` | `delivered/sent`                | 98% SMS  | Burn rate > 10x (1 ч)   |

## Дашборды

- **Executive:** GMV, заказы, регистрации, выручка, обновление раз в минуту (Артефакт 2).
- **SLO:** error budget по сервисам; burn rate.
- **Service:** latency, traffic, errors, saturation.
- **Partners:** ошибки, latency, доступность M-Pesa, Flutterwave, Paystack, Sendbox, Sendy, SMS, WhatsApp.
- **Cache:** hit ratio, invalidation lag, stale reads.
- **Queue:** depth, lag, DLQ.

## Алерты и инциденты

- **Page:** burn rate > 14,4x (1 ч); партнёрский сбой > 5 мин; потеря региона.
- **Ticket:** burn rate > 6x (6 ч); queue lag > 5 мин; cache hit ratio < 80%.
- **Incident:** превышение error budget; деградация p99 > 2x SLO; потеря данных.
- **Runbooks:** для каждого критического сервиса; ссылки в алертах.

## Диаграмма

- Исходник: [`diagrams/observability-architecture.puml`](./diagrams/observability-architecture.puml)
- Рендер: [`diagrams/observability-architecture.png`](./diagrams/observability-architecture.png)