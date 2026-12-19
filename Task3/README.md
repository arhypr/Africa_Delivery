# Task 3 — NFR, Availability Strategy & Observability

## Состав директории

| Файл                                                                                     | Назначение                                                                                                          |
|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| [`nfr-registry.md`](./nfr-registry.md)                                                   | Реестр нефункциональных требований: ID, категория, требование, метрика, целевое значение, способ проверки, источник |
| [`availability-economics.md`](./availability-economics.md)                               | Экономическое обоснование уровня доступности: стоимость каждой девятки, бюджет ошибок, выбранный уровень            |
| [`quality-attribute-scenarios.md`](./quality-attribute-scenarios.md)                     | Quality Attribute Scenarios: доступность, задержка P99, пропускная способность, RTO/RPO                             |
| [`fmea.md`](./fmea.md)                                                                   | Failure Mode Analysis: минимум 10 точек отказа, включая партнёрские интеграции; RPN и меры                          |
| [`adr-002-caching-strategy.md`](./adr-002-caching-strategy.md)                           | ADR № 2 «Стратегия кеширования»: что, где, TTL, инвалидация                                                         |
| [`observability.md`](./observability.md)                                                 | Стратегия наблюдаемости: четыре золотых сигнала, метрики, логи, трейсы, инструменты, связь с SLI                    |
| [`slo/catalog.md`](./slo/catalog.md)                                                     | SLO-контракт для Catalog: SLI, SLO, SLA, error budget                                                               |
| [`slo/payments.md`](./slo/payments.md)                                                   | SLO-контракт для Payments: SLI, SLO, SLA, error budget                                                              |
| [`slo/notifications.md`](./slo/notifications.md)                                         | SLO-контракт для Notifications: SLI, SLO, SLA, error budget                                                         |
| [`diagrams/observability-architecture.puml`](./diagrams/observability-architecture.puml) | Схема сбора телеметрии, исходник                                                                                    |
| [`diagrams/observability-architecture.png`](./diagrams/observability-architecture.png)   | Схема сбора телеметрии, рендер                                                                                      |
| [`diagrams/caching-strategy.puml`](./diagrams/caching-strategy.puml)                     | Схема многоуровневого кеширования, исходник                                                                         |
| [`diagrams/caching-strategy.png`](./diagrams/caching-strategy.png)                       | Схема многоуровневого кеширования, рендер                                                                           |

## Как читать

1. [`availability-economics.md`](./availability-economics.md) — почему выбран именно такой уровень доступности и сколько
   стоит каждая девятка.
2. [`nfr-registry.md`](./nfr-registry.md) — измеримые требования, включая CNCF-критерии.
3. [`slo/catalog.md`](./slo/catalog.md), [`slo/payments.md`](./slo/payments.md), [
   `slo/notifications.md`](./slo/notifications.md) — контракты по трём ключевым сервисам.
4. [`quality-attribute-scenarios.md`](./quality-attribute-scenarios.md) — сценарии качества.
5. [`fmea.md`](./fmea.md) — точки отказа и меры защиты.
6. [`adr-002-caching-strategy.md`](./adr-002-caching-strategy.md) — кеширование: TTL и инвалидация.
7. [`observability.md`](./observability.md) — как измеряются SLI и что считается инцидентом.

## Ключевые выводы

- **$12 000/мин — оценка инвестора для целевого масштаба, а не для MVP.** На MVP при GMV $7,5M/год
  выручка ~$14/мин; 99,9% более чем достаточно. Для целевого масштаба 99,99% экономически оправдано, но не в бюджете $
  5k/мес и 6 контракторов.
- **Выбранный уровень на MVP:** Catalog — 99,9%, Notifications — 99,9%, Payments — 99,95%. 99,99% — post-MVP с
  триггером: 500k активных пользователей или 2M заказов/квартал.
- **Error budget:** Catalog/Notifications — 43,2 мин/мес; Payments — 21,6 мин/мес. Превышение → incident, postmortem,
  release freeze.
- **FMEA включает партнёров:** M-Pesa, Flutterwave, Paystack, Sendbox, Sendy, SMS-шлюз, WhatsApp Business API, а также
  БД, очередь, кеш, регион.
- **Кеширование:** многоуровневое — CDN → Redis → in-process; TTL и инвалидация по событиям для каждого типа данных; не
  «Redis как универсальный кеш».
- **Наблюдаемость:** OTel Collector → Prometheus / Loki / Tempo → Grafana; четыре золотых сигнала; SLI считаются из тех
  же метрик, что и алерты.