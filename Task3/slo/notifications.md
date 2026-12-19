# SLO Contract — Notifications

> Task 3. Структура по модели OpenSLO: SLI, SLO, SLA.
> Сервис: Notifications (SMS, WhatsApp, push). Владелец: Notifications team.

## Service

- **Name:** notifications
- **Description:** отправка SMS, WhatsApp, push; retry; статусы доставки.
- **Owner:** Engineering (Notifications team)
- **Consumers:** Ordering, Payments, Seller, Marketing.

## SLI

| SLI                  | Описание                                        | Источник                         | Формула                                                                                                                         |
|----------------------|-------------------------------------------------|----------------------------------|---------------------------------------------------------------------------------------------------------------------------------|
| **Availability**     | Доля успешных запросов к Notifications API      | Prometheus `http_requests_total` | `sum(rate(http_requests_total{job="notifications",code!~"5.."}[5m])) / sum(rate(http_requests_total{job="notifications"}[5m]))` |
| **Delivery success** | Доля доставленных сообщений от отправленных     | Provider callbacks               | `delivered / sent` (по каналам)                                                                                                 |
| **Latency p95**      | p95 latency от постановки в очередь до отправки | Queue metrics                    | `histogram_quantile(0.95, sum(rate(notification_delivery_seconds_bucket[5m])) by (le))`                                         |
| **Queue lag**        | Задержка очереди                                | Queue metrics                    | `now() - oldest_message_timestamp`                                                                                              |

## SLO

| SLO                     | Target      | Window  | Error budget          | Burn rate alert       |
|-------------------------|-------------|---------|-----------------------|-----------------------|
| Availability            | **99,9%**   | 30 дней | 43,2 мин/мес          | 14,4x за 1 ч → page   |
| Delivery success (SMS)  | **98%**     | 30 дней | 2% сообщений          | 10x за 1 ч → ticket   |
| Delivery success (push) | **95%**     | 30 дней | 5% сообщений          | 10x за 1 ч → ticket   |
| Latency p95 (SMS)       | **< 60 s**  | 30 дней | 0,1% сообщений > 60 s | 14,4x за 1 ч → ticket |
| Queue lag               | **< 5 мин** | 24 ч    | 1% окон               | > 5 мин → ticket      |

## SLA

- **Гарантия бизнесу:** Notifications доступны 99,9% в месяц; SMS delivery ≥ 98%; push ≥ 95%; p95 SMS < 60 s.
- **При нарушении:**
    - Превышение error budget → incident, postmortem.
    - Delivery success < 98% → эскалация к SMS-провайдеру, retry, уведомление Support.
    - Queue lag > 5 мин → масштабирование consumer, уведомление on-call.
    - Потеря сообщения → повторная отправка, аудит.
- **Компенсация:** внутренний SLA; для партнёров — по договору.

## Measurement & alerting

- **Prometheus:** `notifications_availability`, `notifications_delivery_success`, `notifications_latency_p95`.
- **Grafana:** dashboard `Notifications SLO`.
- **Alerts:** burn rate > 14,4x (1 ч) → page; > 6x (6 ч) → ticket; queue lag > 5 мин → ticket.
- **Review:** еженедельно; error budget policy — ежемесячно.