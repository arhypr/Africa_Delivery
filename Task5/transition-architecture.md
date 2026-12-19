# Transition Architecture — Africa Delivery

> Task 5. Как MVP эволюционирует в целевую архитектуру без переписывания.
> Источники: Task2 `adr-001-architecture-style.md`, Task4 `adr-003-data-residency.md`, `roadmap.md`.

## Assumptions

- **MVP:** модульный монолит на Go, PostgreSQL, managed queue, один primary (af-south-1) + локальный NG + KE serving
  copy.
- **Триггеры пересмотра:** 500k активных пользователей, 2M заказов/квартал, команда >10, GMV > $50M/год.
- **Обратимость:** data classification, storage abstraction, policy-as-code, контейнеры, anti-corruption layer.
- **Целевая архитектура (target state):** микросервисы/event-driven, Kafka, multi-region active-active, 99,99%, RPO 0,
  CNCF-certified, собственный логистический движок (опционально).

## Состояния

### Сейчас → MVP (месяц 2)

| Аспект            | Сейчас         | MVP                                                    | Что меняется                                                                      |
|-------------------|----------------|--------------------------------------------------------|-----------------------------------------------------------------------------------|
| **Стиль**         | greenfield     | Modular monolith (Go)                                  | Модули: Catalog, Ordering, Payments, Notifications, Fulfillment, Seller, Identity |
| **БД**            | —              | PostgreSQL (managed)                                   | Multi-AZ; NG PII — in-country; KE serving copy                                    |
| **Очередь**       | —              | Managed queue                                          | Async: уведомления, логистика, платежи                                            |
| **Платежи**       | —              | Партнёры (Flutterwave, M-Pesa) + anti-corruption layer | Партнёрская модель; routing                                                       |
| **Логистика**     | —              | Партнёры (Sendbox, Sendy) + anti-corruption layer      | Партнёрская модель                                                                |
| **Уведомления**   | —              | SMS, WhatsApp, push                                    | Orchestrator                                                                      |
| **Регионы**       | —              | af-south-1 + local NG + KE serving copy                | Data residency (ADR-003)                                                          |
| **Наблюдаемость** | —              | OTel + Prometheus/Grafana/Loki/Tempo                   | SLI/SLO (Task3)                                                                   |
| **CI/CD**         | —              | ArgoCD, GitOps                                         | Декларативно                                                                      |
| **SLO**           | —              | Catalog 99,9%, Payments 99,95%, Notifications 99,9%    | Error budget                                                                      |
| **Команда**       | 6 контракторов | 6 контракторов                                         | Без изменений                                                                     |

### MVP → Месяц 6

| Аспект             | MVP                  | Месяц 6                                                                                                                        | Что меняется                          |
|--------------------|----------------------|--------------------------------------------------------------------------------------------------------------------------------|---------------------------------------|
| **Функции**        | Core buyer journey   | + Returns, track & trace, seller dashboard, USSD/SMS offline, локализация, fraud rules, Paystack/card/bank/cash, pickup points | Расширение модулей; без переписывания |
| **Платежи**        | Flutterwave, M-Pesa  | + Paystack, card, bank, cash                                                                                                   | Anti-corruption layer уже готов       |
| **Логистика**      | Sendbox, Sendy       | + pickup points                                                                                                                | Партнёрский API                       |
| **Уведомления**    | SMS, WhatsApp, push  | + USSD/SMS order                                                                                                               | Orchestrator                          |
| **SLO**            | 99,9% / 99,95%       | Пересмотр Payments до 99,99% при триггере                                                                                      | Error budget policy                   |
| **Регионы**        | af-south-1 + NG + KE | + расширение на 5 стран                                                                                                        | Data residency per country            |
| **Команда**        | 6                    | 6 + пересмотр с CFO                                                                                                            | Триггер: 500k пользователей           |
| **Инфраструктура** | $4k/мес              | $5k/мес (в пределах лимита)                                                                                                    | —                                     |

### Месяц 6 → Месяц 12

| Аспект             | Месяц 6                       | Месяц 12                                                                                                                     | Что меняется                                                                        |
|--------------------|-------------------------------|------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| **Стиль**          | Modular monolith              | Модульный монолит + выделение сервисов при триггере                                                                          | Выделение Catalog/Payments/Notifications в отдельные сервисы при 500k пользователей |
| **Очередь**        | Managed queue                 | Kafka (при 2M заказов/квартал)                                                                                               | Event-driven backbone                                                               |
| **Функции**        | Core + expansion              | + B2B, multi-currency wallet, BNPL, AI-рекомендации, live-stream, ML-антифрод, GraphQL API, videofixация ПВЗ (legal cleared) | Расширение                                                                          |
| **Платежи**        | Flutterwave, M-Pesa, Paystack | + BNPL, multi-currency wallet                                                                                                | Партнёрская модель                                                                  |
| **Логистика**      | Sendbox, Sendy                | + собственный движок (опционально)                                                                                           | Anti-corruption layer позволяет заменить партнёра                                   |
| **Регионы**        | 5 стран                       | 5 стран → расширение                                                                                                         | Multi-region active-active (при 99,99%)                                             |
| **SLO**            | 99,9% / 99,95%                | 99,99% (Payments, Catalog)                                                                                                   | RPO 0; multi-region                                                                 |
| **Команда**        | 6 + пересмотр                 | + SRE, локальные консультанты                                                                                                | Триггер: команда >10                                                                |
| **Инфраструктура** | $5k/мес                       | $8–10k/мес (пересмотр с CFO)                                                                                                 | Обоснование через TCO и GMV                                                         |
| **CNCF**           | CNCF-ready                    | CNCF-certified                                                                                                               | Сертификация                                                                        |

## Что не меняется (инварианты)

- **Data classification** — основа обратимости.
- **Storage abstraction / repository layer** — смена backend без переписывания.
- **Anti-corruption layer** для партнёров — замена партнёра не переписывает ядро.
- **Policy-as-code** — изменение residency без релиза.
- **Контейнеры / IaC** — portable.
- **Consent management** — с первого дня.
- **Маскирование / шифрование / CMEK** — с первого дня.
- **Наблюдаемость** — с первого дня.
- **API-first** — OpenAPI.
- **GitOps** — ArgoCD.

## Триггеры перехода

| Триггер                                   | Что меняется                                                      | Как                                                       |
|-------------------------------------------|-------------------------------------------------------------------|-----------------------------------------------------------|
| **500k активных пользователей**           | Выделение сервисов (Catalog, Payments, Notifications) из монолита | Модульные границы уже есть; выделение — без переписывания |
| **2M заказов/квартал**                    | Kafka как backbone                                                | Managed queue → Kafka; event-driven                       |
| **GMV > $50M/год**                        | 99,99%, multi-region active-active                                | Второй регион; RPO 0                                      |
| **Команда > 10**                          | SRE-функция; пересмотр ADR-001                                    | Оргструктура                                              |
| **Заключение юриста (4–6 недель)**        | Уточнение residency / retention                                   | Policy-as-code; миграция данных                           |
| **Legal clearance для видеофиксации ПВЗ** | Видеофиксация                                                     | Post-MVP                                                  |
| **Фактическая комиссия > 2,5% GMV**       | Пересмотр платёжного провайдера / pass-through                    | ADR-004 trigger                                           |

## Диаграмма перехода

```mermaid
flowchart LR
    subgraph MVP["MVP (месяц 2)"]
        MM["Modular Monolith (Go)"]
        PG["PostgreSQL"]
        MQ["Managed Queue"]
        ACP["Anti-corruption layer"]
    end
    subgraph M6["Месяц 6"]
        MM2["Modular Monolith + расширения"]
        PG2["PostgreSQL"]
        MQ2["Managed Queue"]
        ACP2["Anti-corruption layer"]
        NEW6["Returns, track&trace, seller dashboard, USSD, локализация, fraud rules"]
    end
    subgraph M12["Месяц 12"]
        MS["Выделенные сервисы (при 500k)"]
        KAFKA["Kafka (при 2M заказов)"]
        MR["Multi-region active-active (при GMV > $50M)"]
        ACP3["Anti-corruption layer"]
        NEW12["B2B, BNPL, wallet, AI, live-stream, ML, GraphQL"]
    end
    MM --> MM2 --> MS
    PG --> PG2 --> PG2
    MQ --> MQ2 --> KAFKA
    ACP --> ACP2 --> ACP3
    NEW6 --> NEW12
```

## Стоимость перехода

| Переход                | Оценка                       | Комментарий                                                    |
|------------------------|------------------------------|----------------------------------------------------------------|
| MVP → месяц 6          | ~$50–80k (в пределах TCO)    | Расширение модулей; без переписывания                          |
| Месяц 6 → месяц 12     | ~$150–250k (пересмотр с CFO) | Выделение сервисов, Kafka, multi-region; обоснование через GMV |
| При 500k пользователей | ~$50–100k                    | Выделение сервисов; модульные границы уже есть                 |
| При 2M заказов/квартал | ~$80–120k                    | Kafka; event-driven                                            |
| При GMV > $50M         | ~$200–300k                   | Multi-region active-active; 99,99%                             |
