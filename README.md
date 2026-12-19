# Africa Delivery

**Мультикатегорийный маркетплейс для Африки.** Запуск 15 октября 2026: Нигерия и Кения, затем ЮАР. Через год — 5 стран,
B2B, >1 млн пользователей. Через три — 12–15 стран, 40% рынка. Ставка на низкую цену и объём, mobile-first (3G/4G,
USSD/SMS), доверие и seller payout в тот же день.

**Контекст.** Инвестор требует запуск 15 октября, «не падать», данные в стране, seller payout в тот же день и «дёшево».
CFO
фиксирует $5 000/мес на облако, 6 контракторов, headcount frozen, комиссии <2,5% GMV. CTO требует 10 млн пользователей с первого дня, 40–50 микросервисов, Kubernetes multi-cluster, Istio, Kafka, Oracle, multi-cloud, active-active, RPO 0, 99,99%, build-not-buy. Юрист предупреждает: лицензия на платежи нереалистична, data residency требует локализации, не финализировать архитектуру до заключения через 4–6 недель. PM уволился, оставив 29 функций «все P0». Маркетинг уже оплатил рекламу на $
180k с обещаниями, которые нельзя изменить.

**Задача архитектора.** Превратить противоречивые входные материалы в работающую архитектуру, которую можно защитить
перед всеми стейкхолдерами, запуститься 15 октября и не закрыть путь к 10 млн пользователей.

## Задания

| #                          | Тема                                     | Что внутри                                                                                                                              | Ключевой вывод                                                                                                   |
|----------------------------|------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------|
| [Task1](./Task1/README.md) | Stakeholder Matrix & Architecture Canvas | Карта стейкхолдеров, Architecture Canvas, реестр противоречий (C-01…C-10), открытые вопросы                                             | 10 взаимоисключающих требований; решающий голос — инвестор; финансовое вето — CFO; юридическое вето — регуляторы |
| [Task2](./Task2/README.md) | Architecture Vision & Style Selection    | Сравнение A/B/C, ADR-001, C4 Context, Use Case, Architecture Vision, TCO, слайд и транскрипт для Найроби                                | Modular Monolith на Go; TCO 5 лет ex-транзакций $6,5M vs $9,2M vs $20,2M                                         |
| [Task3](./Task3/README.md) | NFR, Availability & Observability        | NFR-реестр, SLO-контракты (Catalog, Payments, Notifications), QAS, FMEA, ADR-002, observability                                         | MVP 99,9% / 99,95%; 99,99% — post-MVP с триггером; caching — многоуровневый с TTL и инвалидацией                 |
| [Task4](./Task4/README.md) | Data Residency & Failover                | Regulatory analysis, Data Residency Map, cloud regions comparison, ADR-003, C4 Container, Deployment, failover plan, reversibility plan | NG PII — in-country; KE — serving copy; SA — af-south-1; купленная SMS-база 410k не используется                 |
| [Task5](./Task5/README.md) | MVP Roadmap & Build/Buy/Partner          | Capability Map L1/L2, Value Stream, services, roadmap (4 точки), ADR-004, Transition Architecture, risk register, team org              | 8 из 29 функций PM в MVP; платежи/логистика — партнёры; 6 контракторов remote-first, follow-the-sun on-call      |

Каждая задача самодостаточна: подробное описание, списки файлов и допущения — в её `README.md`.

## ADR Index

| ADR     | Title                                 | Status                 | Location                                                                     |
|---------|---------------------------------------|------------------------|------------------------------------------------------------------------------|
| ADR-001 | Architecture Style — Modular Monolith | Accepted               | [Task2/adr-001-architecture-style.md](./Task2/adr-001-architecture-style.md) |
| ADR-002 | Caching Strategy                      | Accepted               | [Task3/adr-002-caching-strategy.md](./Task3/adr-002-caching-strategy.md)     |
| ADR-003 | Data Residency Strategy               | Accepted (provisional) | [Task4/adr-003-data-residency.md](./Task4/adr-003-data-residency.md)         |
| ADR-004 | Payment Provider Strategy             | Accepted               | [Task5/adr-004-payment-provider.md](./Task5/adr-004-payment-provider.md)     |

Все ADR — по единому шаблону, сквозная нумерация 001–004, каждое решение прослеживается до ID противоречия
из [Task1/contradictions.md](./Task1/contradictions.md).

## Диаграммы

Все диаграммы — diagram-as-code (PlantUML/Mermaid). В каждой задаче в `diagrams/` лежат исходник и рендер (`.png`).
Индекс — в `README.md` соответствующей задачи.

## Ключевые решения (TL;DR)

- **Стиль:** Modular Monolith на Go; PostgreSQL; managed queue; 1 регион + warm standby; партнёры для
  платежей/логистики. [ADR-001](./Task2/adr-001-architecture-style.md)
- **Бюджет:** $5 000/мес hard ceiling; 6 контракторов; headcount frozen. [C-01](./Task1/contradictions.md)
- **TCO (5 лет, ex-транзакций):** A — $6,5M, B — $9,2M, C — $20,2M. Стоимость заказа год 2: A — $0,48, B — $0,59, C — $
  1,39. [tco-model-summary.md](./Task2/tco-model-summary.md)
- **Доступность:** MVP 99,9% / 99,95%; 99,99% — post-MVP с
  триггером. [availability-economics.md](./Task3/availability-economics.md)
- **Данные:** NG PII — in-country; KE — serving copy; SA PII — af-south-1; SMS-база 410k — не используется без
  opt-in. [ADR-003](./Task4/adr-003-data-residency.md)
- **Платежи:** Flutterwave, M-Pesa, Paystack с routing и anti-corruption layer; комиссия ≤ 2,5%
  GMV. [ADR-004](./Task5/adr-004-payment-provider.md)
- **Скоуп MVP:** 8 из 29 функций PM. [roadmap.md](./Task5/roadmap.md)

## Допущения

Все допущения — в разделах `## Assumptions` каждого документа. Ключевые: $5k — hard ceiling; 99,99% — target с gap на
MVP; NG PII не во Франкфурте до заключения юриста; платежи/логистика — партнёры; Oracle не используется; SMS-база 410k
не используется без consent.
