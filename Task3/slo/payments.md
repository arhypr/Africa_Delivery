# SLO Contract — Payments

> Task 3. Структура по модели OpenSLO: SLI, SLO, SLA.
> Сервис: Payments (оркестрация платежей, партнёры M-Pesa, Flutterwave, Paystack). Владелец: Payments team.

## Service

- **Name:** payments
- **Description:** приём платежей, статусы, возвраты, сверка с партнёрами.
- **Owner:** Engineering (Payments team)
- **Consumers:** Buyer app, Ordering, Finance, Support.

## SLI

| SLI                      | Описание                                                   | Источник                         | Формула                                                                                                               |
|--------------------------|------------------------------------------------------------|----------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| **Availability**         | Доля успешных запросов к Payments API                      | Prometheus `http_requests_total` | `sum(rate(http_requests_total{job="payments",code!~"5.."}[5m])) / sum(rate(http_requests_total{job="payments"}[5m]))` |
| **Payment success rate** | Доля успешных подтверждений провайдера от валидных попыток | Payment events                   | `successful_provider_confirmations / valid_payment_attempts` (исключая user cancellations)                            |
| **Latency p99**          | p99 latency Payments API (включая партнёра)                | Prometheus histogram             | `histogram_quantile(0.99, sum(rate(payment_duration_seconds_bucket[5m])) by (le))`                                    |
| **Reconciliation lag**   | Задержка сверки с партнёром                                | Job metrics                      | `now() - last_successful_reconciliation`                                                                              |

## SLO

| SLO                  | Target       | Window  | Error budget        | Burn rate alert     |
|----------------------|--------------|---------|---------------------|---------------------|
| Availability         | **99,95%**   | 30 дней | 21,6 мин/мес        | 14,4x за 1 ч → page |
| Payment success rate | **99,5%**    | 30 дней | 0,5% попыток        | 10x за 1 ч → page   |
| Latency p99          | **< 5 s**    | 30 дней | 0,1% запросов > 5 s | 14,4x за 1 ч → page |
| Reconciliation lag   | **< 15 мин** | 24 ч    | 1% окон             | > 15 мин → ticket   |

## SLA

- **Гарантия бизнесу:** Payments доступны 99,95% в месяц; success rate ≥ 99,5%; p99 < 5 s.
- **При нарушении:**
    - Превышение error budget → incident, postmortem, release freeze.
    - Success rate < 99,5% → эскалация к партнёру, ручная сверка, уведомление Finance.
    - Reconciliation lag > 15 мин → ручная сверка, уведомление CFO.
    - Потеря платежа / расхождение → incident, возврат, уведомление регулятора при необходимости.
- **Компенсация:** внутренний SLA; для партнёров — по договору.

## Measurement & alerting

- **Prometheus:** `payments_availability`, `payments_success_rate`, `payments_latency_p99`.
- **Grafana:** dashboard `Payments SLO`.
- **Alerts:** burn rate > 14,4x (1 ч) → page; > 6x (6 ч) → ticket; partner error rate > 5% → page.
- **Review:** ежедневно; error budget policy — еженедельно.