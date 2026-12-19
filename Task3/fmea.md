# FMEA — Africa Delivery

> Task 3. Failure Mode Analysis. Минимум 5 строк; включены партнёрские интеграции.
> Шкала 1–10; RPN = S × O × D; порог > 100 — немедленные меры.
> Источники: `nfr-registry.md`, `adr-002-caching-strategy.md`, `observability.md`, Артефакт 5, Артефакт 6.

## Assumptions

- **S** — тяжесть последствий; **O** — вероятность; **D** — сложность обнаружения.
- **Текущие меры** — на MVP; **рекомендуемые** — post-MVP или при превышении порога.
- Партнёрские интеграции включены как компоненты.
- RPN > 100 → действие в текущем спринте; 50–100 → план; < 50 → мониторинг.

## Реестр FMEA

| ID       | Компонент / этап       | Потенциальный вид отказа    | Потенциальное последствие                       | S  | Возможная причина                    | O | Текущие меры контроля                                  | D | RPN     | Рекомендуемое действие                                          | Ответственный      | Статус     |
|----------|------------------------|-----------------------------|-------------------------------------------------|----|--------------------------------------|---|--------------------------------------------------------|---|---------|-----------------------------------------------------------------|--------------------|------------|
| **F-01** | PostgreSQL (primary)   | Недоступность primary       | Catalog/Payments/Notifications деградация       | 9  | Сбой инстанса, исчерпание соединений | 3 | Managed PostgreSQL, warm standby, мониторинг           | 3 | **81**  | Авто failover; connection pool limits; alert on replication lag | DevOps             | Открыт     |
| **F-02** | Redis / кеш            | Потеря кеша                 | Рост latency, нагрузка на DB                    | 6  | Eviction, OOM, сеть                  | 5 | TTL, cache-aside, fallback на DB                       | 3 | **90**  | Circuit breaker; cache warming; мониторинг hit ratio            | DevOps             | Открыт     |
| **F-03** | Очередь (SQS/RabbitMQ) | Задержка / потеря сообщений | Уведомления не доставлены; заказы не обработаны | 7  | Перегрузка, consumer down            | 4 | Retry, DLQ, мониторинг lag                             | 4 | **112** | Auto-scaling consumers; DLQ alert; replay                       | DevOps             | Открыт     |
| **F-04** | M-Pesa API             | Недоступность / таймаут     | Платежи не проходят                             | 9  | Партнёрский сбой                     | 4 | Retry с backoff, circuit breaker, fallback Flutterwave | 3 | **108** | Circuit breaker threshold; fallback routing; partner SLA        | Payments team      | Открыт     |
| **F-05** | Flutterwave API        | Недоступность / ошибки      | Платежи не проходят                             | 9  | Партнёрский сбой                     | 3 | Retry, circuit breaker, fallback M-Pesa                | 3 | **81**  | Fallback routing; partner monitoring                            | Payments team      | Открыт     |
| **F-06** | Paystack API           | Недоступность               | Платежи не проходят                             | 8  | Партнёрский сбой                     | 3 | Retry, circuit breaker                                 | 3 | **72**  | Fallback; partner monitoring                                    | Payments team      | Открыт     |
| **F-07** | Sendbox API (Nigeria)  | Недоступность               | Доставка не создаётся                           | 7  | Партнёрский сбой                     | 4 | Retry, очередь, ручная обработка                       | 4 | **112** | Circuit breaker; fallback партнёр; SLA                          | Logistics team     | Открыт     |
| **F-08** | Sendy API (Kenya)      | Недоступность               | Доставка не создаётся                           | 7  | Партнёрский сбой                     | 4 | Retry, очередь, ручная обработка                       | 4 | **112** | Circuit breaker; fallback партнёр; SLA                          | Logistics team     | Открыт     |
| **F-09** | SMS-шлюз               | Задержка / потеря SMS       | Пользователь не получил код/уведомление         | 6  | Партнёрский сбой, перегрузка         | 4 | Retry, fallback канал, мониторинг                      | 3 | **72**  | Fallback на push/WhatsApp; partner SLA                          | Notifications team | Открыт     |
| **F-10** | WhatsApp Business API  | Недоступность / rate limit  | Онбординг продавца, уведомления                 | 6  | Партнёрский сбой, лимиты             | 4 | Retry, fallback на SMS/USSD                            | 4 | **96**  | Fallback; rate limit monitoring                                 | Notifications team | Открыт     |
| **F-11** | Регион (primary)       | Потеря региона              | Вся система недоступна                          | 10 | Авария провайдера                    | 2 | Warm standby; DR-учения                                | 5 | **100** | Авто failover; regular DR drills; RTO/RPO тесты                 | DevOps             | Открыт     |
| **F-12** | CDN                    | Недоступность               | Изображения не грузятся                         | 4  | Провайдерский сбой                   | 3 | Fallback origin; мониторинг                            | 3 | **36**  | Multi-CDN post-MVP                                              | DevOps             | Мониторинг |
| **F-13** | DNS                    | Ошибка / отравление         | Система недоступна                              | 9  | Ошибка конфигурации                  | 2 | Managed DNS; мониторинг                                | 4 | **72**  | DNSSEC; secondary DNS                                           | DevOps             | Открыт     |
| **F-14** | Кеш инвалидация        | Устаревшие данные           | Неверные цены/наличие                           | 6  | Событие не доставлено                | 4 | TTL fallback; event-driven invalidation                | 4 | **96**  | Monitoring invalidation lag; audit                              | Catalog team       | Открыт     |

## Приоритетные действия (RPN > 100)

1. **F-03** — auto-scaling consumers; DLQ alert; replay.
2. **F-04** — circuit breaker threshold; fallback routing; partner SLA.
3. **F-07 / F-08** — circuit breaker; fallback партнёр; SLA.
4. **F-11** — авто failover; DR-учения.

## Пересмотр

- Дата пересмотра: ежемесячно; после каждого инцидента.
- Порог: RPN > 100 → действие в текущем спринте.