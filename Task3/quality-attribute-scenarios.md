# Quality Attribute Scenarios — Africa Delivery

> Task 3. Минимум 5 сценариев; по шесть полей: Source, Stimulus, Artifact, Environment, Response, Response Measure.
> Источники: Артефакт 1, 2, 5; `availability-economics.md`; `nfr-registry.md`.

## Assumptions

- **SLO по сервисам**, не единый на систему.
- **MVP:** один регион + warm standby; 99,9% Catalog/Notifications, 99,95% Payments.
- **RTO/RPO** — для MVP; 0 RPO — post-MVP.
- **Партнёры** (M-Pesa, Flutterwave, Sendbox, Sendy, SMS) — внешние системы с собственными сбоями.

## Сценарии

| ID         | Source             | Stimulus                                   | Artifact                         | Environment            | Response                                                                           | Response Measure                                                |
|------------|--------------------|--------------------------------------------|----------------------------------|------------------------|------------------------------------------------------------------------------------|-----------------------------------------------------------------|
| **QAS-01** | Внешний мониторинг | Потеря доступности основного региона       | Catalog, Payments, Notifications | Нормальная работа, пик | Автоматический failover на warm standby; переключение трафика; уведомление on-call | RTO < 15 мин; RPO < 5 мин; SLO не нарушен                       |
| **QAS-02** | Пользователь       | 10 000 одновременных запросов к каталогу   | Catalog API                      | Пик распродажи         | Горизонтальное масштабирование; кеш; rate limiting                                 | p99 < 500 ms; error rate < 0,1%; SLO 99,9%                      |
| **QAS-03** | Пользователь       | Оплата через M-Pesa                        | Payments                         | Нормальная работа      | Вызов партнёра; retry с backoff; circuit breaker; fallback на Flutterwave при сбое | p99 < 5 s; success rate ≥ 99,5%; SLO 99,95%                     |
| **QAS-04** | Партнёр            | M-Pesa недоступен 10 мин                   | Payments                         | Нормальная работа      | Circuit breaker открывается; retry; fallback на Flutterwave; очередь; уведомление  | Потеря < 0,5% платежей; восстановление < 15 мин; SLO не нарушен |
| **QAS-05** | Партнёр            | Sendbox/Sendy недоступен                   | Fulfillment                      | Нормальная работа      | Retry с backoff; очередь; ручная обработка; уведомление                            | Заказ не потерян; задержка < 30 мин; SLO не нарушен             |
| **QAS-06** | Пользователь       | Отправка SMS/push                          | Notifications                    | Нормальная работа      | Очередь; retry; fallback на альтернативный канал                                   | p95 SMS < 60 s; delivery ≥ 98%; SLO 99,9%                       |
| **QAS-07** | Регулятор / аудит  | Запрос на данные нигерийского пользователя | Data storage                     | Нормальная работа      | Данные в стране; аудит-лог; ответ в срок                                           | 100% PII в Nigeria; ответ < 72 ч; NDPR соблюдён                 |
| **QAS-08** | Инвестор           | Просмотр live dashboard                    | Analytics                        | Запуск                 | Данные обновляются раз в минуту; доступность                                       | Refresh ≤ 60 s; uptime 99,9%                                    |
| **QAS-09** | Система            | Рост нагрузки x10 за 1 ч                   | Catalog, Payments                | Пик                    | HPA; очередь; кеш; деградация non-critical                                         | p99 < 2x SLO; error rate < 1%; SLO не нарушен                   |
| **QAS-10** | Злоумышленник      | DDoS на API                                | All                              | Нормальная работа      | WAF; rate limiting; block; алерт                                                   | Легитимный трафик не деградирует; p99 < 2x SLO                  |