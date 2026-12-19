# Task 5 — MVP Roadmap, Build/Buy/Partner & Team

## Состав директории

| Файл                                                           | Назначение                                                                                              |
|----------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| [`capability-map.md`](./capability-map.md)                     | Capability Map L1/L2 + Build/Buy/Partner + обоснование, стоимость, риск                                 |
| [`diagrams/value-stream.puml`](./diagrams/value-stream.puml)   | Value Stream Diagram с нанесёнными capabilities, исходник                                               |
| [`diagrams/value-stream.png`](./diagrams/value-stream.png)     | Value Stream Diagram, рендер                                                                            |
| [`services-per-capability.md`](./services-per-capability.md)   | Capability → продукт/сервис → владелец → внешняя зависимость                                            |
| [`roadmap.md`](./roadmap.md)                                   | Roadmap: месяц 1, месяц 2 (MVP), месяц 6, месяц 12; Gantt (Mermaid); что сокращено и по какому критерию |
| [`transition-architecture.md`](./transition-architecture.md)   | Переходная архитектура: сейчас → MVP → 12 мес.; что меняется на каждом шаге без переписывания           |
| [`risk-register.md`](./risk-register.md)                       | Реестр рисков: вероятность, влияние, митигация, владелец, триггер                                       |
| [`team-organization.md`](./team-organization.md)               | Оргструктура: Найроби vs remote; 24/7 on-call при 6 контракторах в разных часовых поясах                |
| [`adr-004-payment-provider.md`](./adr-004-payment-provider.md) | ADR № 4 «Выбор платёжного провайдера»: география, комиссия ≤ 2,5% GMV, routing                          |

## Ключевые выводы

- **Из 29 функций PM в MVP вошло 8** — customer-facing core buyer journey. Остальные 21 сокращены или отложены. Критерий
  отбора: **MVP definition из `Materials-for-the-project-work.txt`** + 8 недель + $5k/мес + 6 контракторов +
  безопасность/legal. Ни одна функция
  не попала в MVP «по умолчанию».
- **Build:** Catalog, Ordering, Identity, Seller onboarding (web/mini-app), Notifications orchestrator, базовый
  Executive dashboard, Consent.
- **Partner:** Payments (Flutterwave, M-Pesa, Paystack), Logistics (Sendbox, Sendy), SMS/USSD, WhatsApp Business API,
  Push (APNs/FCM), CDN.
- **Buy:** Observability stack, CI/CD, KMS, managed PostgreSQL, managed queue.
- **CTO-позиция build-not-buy рассмотрена по цифрам:** своя логистика — ~6 мес / 4 инженера (Артефакт 5); в 8 недель и 6
  контракторов не помещается. Своя платёжная оркестрация — требует лицензии/партнёрства (Артефакт 3). Отклонено для MVP,
  anti-corruption layer сохраняет возможность собственного движка post-MVP.
- **Roadmap:** Месяц 1 — foundation; Месяц 2 — MVP launch 15.10; Месяц 6 — returns, track & trace, seller dashboard,
  USSD/SMS offline order, локализация; Месяц 12 — 5 стран, B2B, >1M пользователей.
- **Команда:** 6 контракторов, **remote-first** (Найроби не обязателен); follow-the-sun on-call 24/7 с эскалацией;
  якорный часовой пояс EAT.
- **Платёжный провайдер:** партнёрская модель с routing; комиссия target ≤ 2,5% GMV через negotiated rates + routing +
  pass-through при превышении; триггер пересмотра — фактическая комиссия > 2,5%.

## Как читать

1. [`capability-map.md`](./capability-map.md) — что платформа умеет и как это реализуется.
2. [`diagrams/value-stream.puml`](./diagrams/value-stream.puml) — поток ценности с capabilities.
3. [`services-per-capability.md`](./services-per-capability.md) — какой сервис закрывает capability и кто владелец.
4. [`roadmap.md`](./roadmap.md) — что и когда; какие 21 функция сокращены и почему.
5. [`transition-architecture.md`](./transition-architecture.md) — как MVP эволюционирует без переписывания.
6. [`risk-register.md`](./risk-register.md) — что может пойти не так и что делаем.
7. [`team-organization.md`](./team-organization.md) — кто, где, как дежурит.
8. [`adr-004-payment-provider.md`](./adr-004-payment-provider.md) — выбор платёжного провайдера и комиссионная модель.