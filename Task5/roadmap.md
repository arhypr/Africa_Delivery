# Roadmap — Africa Delivery

> Task 5. Четыре контрольные точки: месяц 1, месяц 2 (MVP), месяц 6, месяц 12.
> Источники: `capability-map.md`, `Materials-for-the-project-work.txt`, Артефакт 1, 2, 4, 6, Task2 `adr-001`, Task4
> `adr-003`.

## Assumptions

- **MVP — 15 октября** (месяц 2). 8 недель от старта.
- **6 контракторов**, headcount frozen до декабря (Артефакт 6).
- **$5k/мес** на облако — первые 6 месяцев; после — пересмотр с CFO.
- **29 функций PM** — вход, не обязательство. В MVP — 8.
- **Roadmap — rolling**: пересмотр каждые 2 недели; триггеры рисков — в `risk-register.md`.

## Контрольные точки

### Месяц 1 — Foundation

| Параметр            | Значение                                                                                                                                                                                                                                                                                             |
|---------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Scope**           | Окружения (dev/staging/prod), CI/CD, ArgoCD, OTel, PostgreSQL, managed queue, каркас модулей (Catalog, Ordering, Identity, Payments, Notifications, Seller), API gateway, auth, consent service, app store listings (черновик), платежные партнёрские sandbox, логистические sandbox, app deep links |
| **Команда**         | 6 контракторов: Tech Lead / Architect (1), Backend Go (2), Frontend React Native/PWA (1), DevOps/SRE (1), QA/Support (1)                                                                                                                                                                             |
| **Инфраструктура**  | $2 000/мес (dev + staging + минимальный prod)                                                                                                                                                                                                                                                        |
| **Критерий выхода** | Walking skeleton: buyer может зарегистрироваться, увидеть каталог (тестовые данные), оформить тестовый заказ, получить тестовое уведомление; CI/CD работает; OTel собирает метрики                                                                                                                   |
| **Риски**           | Найм/онбординг; партнёрские sandbox; доступ к локальному NG провайдеру                                                                                                                                                                                                                               |

### Месяц 2 — MVP Launch (15 октября)

| Параметр            | Значение                                                                                                                                                                                                                                                                                                                                                                                    |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Scope**           | Catalog (5 000 SKU, 100 продавцов), Search (basic), Product detail, Cart, Checkout, M-Pesa + Flutterwave, Seller onboarding (web + WhatsApp), Buyer account, SMS/WhatsApp/Push, Order status, Executive dashboard (basic), Verification badge, Consent, Data residency (NG in-country, KE serving copy, SA af-south-1), Audit log, Admin (basic), App Store / Google Play live до 1 октября |
| **Команда**         | 6 контракторов + on-call rotation                                                                                                                                                                                                                                                                                                                                                           |
| **Инфраструктура**  | $4 000/мес (prod + staging + DR standby)                                                                                                                                                                                                                                                                                                                                                    |
| **Критерий выхода** | Запуск 15.10; 100 продавцов / 5 000 SKU; успешный платёж M-Pesa/Flutterwave; SMS/WhatsApp доставлены; p95 < 2 сек до первого товара; live dashboard обновляется раз в минуту; SLO 99,9% / 99,95%                                                                                                                                                                                            |
| **Что сокращено**   | 21 функция PM — см. таблицу ниже                                                                                                                                                                                                                                                                                                                                                            |

### Месяц 6 — Expansion

| Параметр            | Значение                                                                                                                                                                                                                                                                                                                      |
|---------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Scope**           | Returns & refunds; Track & trace (Sendbox/Sendy); Seller dashboard (analytics); USSD/SMS offline order; Локализация (EN, FR, SW, HA, YO); Fraud detection (rules); Paystack + card/bank/cash; Pickup points; Seller onboarding USSD; SLO пересмотр (Payments 99,95% → 99,99% при триггере); 5 стран (NG, KE, SA + расширение) |
| **Команда**         | 6 контракторов + пересмотр headcount с CFO (триггер: 500k пользователей / 2M заказов)                                                                                                                                                                                                                                         |
| **Инфраструктура**  | $5 000/мес (в пределах CFO-лимита; при росте — запрос на увеличение)                                                                                                                                                                                                                                                          |
| **Критерий выхода** | Returns работают; track & trace; seller dashboard; USSD-заказ; 5 стран; >1M пользователей target                                                                                                                                                                                                                              |
| **Триггеры**        | 500k активных пользователей → пересмотр ADR-001 (микросервисы?); 2M заказов/квартал → Kafka; GMV > $50M → 99,99%                                                                                                                                                                                                              |

### Месяц 12 — Scale & B2B

| Параметр            | Значение                                                                                                                                                                                                                                                                                                      |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Scope**           | B2B-режим (bulk pricing, quotes, invoices, 30-day credit); Multi-currency wallet; BNPL (partner); AI-рекомендации; Live-stream; Voice search; Dynamic pricing (Jumia scraping); Affiliate/referral; GraphQL API; Videofixация ПВЗ (после legal check); ML-антифрод; PWA + native parity; 5 стран → расширение |
| **Команда**         | 6 контракторов + рост (пересмотр с CFO); SRE-функция; локальные консультанты                                                                                                                                                                                                                                  |
| **Инфраструктура**  | $8–10k/мес (пересмотр с CFO; выход за $5k — обоснование через TCO и GMV)                                                                                                                                                                                                                                      |
| **Критерий выхода** | B2B работает; 5 стран; >1M пользователей; SLO 99,99% для Payments; CNCF-ready                                                                                                                                                                                                                                 |
| **Триггеры**        | 500k пользователей; 2M заказов/квартал; команда >10 → пересмотр ADR-001                                                                                                                                                                                                                                       |

## Gantt (Mermaid)

```mermaid
gantt
    title Africa Delivery — MVP Roadmap
    dateFormat YYYY-MM-DD
    axisFormat %d %b

    section Месяц 1 — Foundation
        Environments, CI/CD, ArgoCD, OTel: a1, 2026-08-18, 14d
        Core modules skeleton: a2, 2026-08-18, 21d
        Auth, consent, API gateway: a3, 2026-08-25, 14d
        Partner sandboxes (payments, logistics): a4, 2026-08-25, 14d
        App store listings (draft): a5, 2026-09-01, 14d

    section Месяц 2 — MVP Launch
        Catalog, search, product detail: b1, 2026-09-08, 14d
        Cart, checkout, order lifecycle: b2, 2026-09-08, 14d
        Payments (M-Pesa, Flutterwave): b3, 2026-09-08, 14d
        Notifications (SMS, WhatsApp, push): b4, 2026-09-15, 7d
        Seller onboarding (web, WhatsApp): b5, 2026-09-15, 7d
        Executive dashboard: b6, 2026-09-22, 7d
        Data residency enforcement: b7, 2026-09-15, 14d
        Load test, DR drill, pen-test: b8, 2026-09-29, 7d
        App Store / Google Play live: milestone, m1, 2026-10-01, 0d
        MVP LAUNCH: milestone, m2, 2026-10-15, 0d

    section Месяц 6 — Expansion
        Returns & refunds: c1, 2026-10-16, 30d
        Track & trace: c2, 2026-11-01, 30d
        Seller dashboard: c3, 2026-11-15, 30d
        USSD/SMS offline order: c4, 2026-12-01, 30d
        Localization (5 languages): c5, 2026-12-15, 30d
        Fraud rules: c6, 2027-01-01, 30d
        Paystack + card/bank/cash: c7, 2027-01-15, 30d
        5 countries: milestone, m3, 2027-04-15, 0d

    section Месяц 12 — Scale & B2B
        B2B mode: d1, 2027-04-16, 60d
        Multi-currency wallet: d2, 2027-05-01, 45d
        BNPL (partner): d3, 2027-05-15, 45d
        AI recommendations: d4, 2027-06-01, 45d
        Live-stream: d5, 2027-06-15, 45d
        ML fraud: d6, 2027-07-01, 45d
        GraphQL API: d7, 2027-07-15, 30d
        Videofixация ПВЗ (legal cleared): d8, 2027-08-01, 30d
        Scale target: milestone, m4, 2027-10-15, 0d
```

## Сокращение списка PM: 29 → 8

| #  | Функция PM                                              | В MVP?       | Критерий                               | Куда                                                             |
|----|---------------------------------------------------------|--------------|----------------------------------------|------------------------------------------------------------------|
| 1  | Каталог (unlimited categories/attributes)               | **Да**       | MVP definition                         | MVP                                                              |
| 2  | Полнотекстовый поиск (5 языков, typo)                   | **Частично** | MVP definition                         | Basic в MVP; 5 языков / typo — месяц 6                           |
| 3  | Голосовой поиск (Swahili/Hausa)                         | Нет          | Не в MVP                               | Месяц 12                                                         |
| 4  | AI-рекомендации                                         | Нет          | Не в MVP                               | Месяц 12                                                         |
| 5  | Live-stream shopping                                    | Нет          | Не в MVP                               | Месяц 12                                                         |
| 6  | Чат покупатель-продавец                                 | Нет          | Не в MVP                               | Месяц 12                                                         |
| 7  | Отзывы с фото/видео                                     | Нет          | Не в MVP                               | Месяц 12                                                         |
| 8  | Онбординг продавца через WhatsApp                       | **Да**       | Требование (Артефакт 2/4)              | MVP                                                              |
| 9  | Онбординг продавца через USSD                           | Нет          | Не в MVP                               | Месяц 6                                                          |
| 10 | Кабинет продавца с аналитикой                           | Нет          | Не в MVP                               | Месяц 6                                                          |
| 11 | Оплата: M-Pesa, Flutterwave, Paystack, card, bank, cash | **Частично** | MVP definition                         | M-Pesa + Flutterwave в MVP; остальное — месяц 6                  |
| 12 | BNPL                                                    | Нет          | Не в MVP                               | Месяц 12                                                         |
| 13 | Мультивалютный кошелёк                                  | Нет          | Не в MVP                               | Месяц 12                                                         |
| 14 | Крипто-лояльность                                       | Нет          | Не в MVP; просьба инвестора — post-MVP | Месяц 12                                                         |
| 15 | Spin-the-wheel                                          | Нет          | Не в MVP                               | Не планируется                                                   |
| 16 | Flash sales                                             | Нет          | Не в MVP                               | Месяц 6 (частично)                                               |
| 17 | Dynamic pricing (Jumia scraping)                        | Нет          | Не в MVP                               | Месяц 12                                                         |
| 18 | Track & trace + live courier map                        | **Частично** | MVP definition                         | Basic status в MVP; track & trace — месяц 6; live map — месяц 12 |
| 19 | Pickup points + videofixация                            | Нет          | Legal check (Артефакт 4)               | Месяц 12 (после legal)                                           |
| 20 | Returns & refunds                                       | Нет          | Не в MVP                               | Месяц 6                                                          |
| 21 | ML-антифрод                                             | Нет          | Не в MVP                               | Месяц 6 (rules); Месяц 12 (ML)                                   |
| 22 | B2B-режим                                               | Нет          | Не в MVP                               | Месяц 12                                                         |
| 23 | Партнёрская/реферальная программа                       | Нет          | Не в MVP                               | Месяц 12                                                         |
| 24 | Офлайн-заказ USSD/SMS                                   | Нет          | Не в MVP                               | Месяц 6                                                          |
| 25 | PWA + native iOS + native Android (parity)              | **Частично** | MVP definition                         | React Native / PWA в MVP; native parity — месяц 12               |
| 26 | Админ-бэк-офис                                          | **Частично** | MVP definition                         | Basic в MVP; полный — месяц 6                                    |
| 27 | Публичный GraphQL API                                   | Нет          | Не в MVP                               | Месяц 12                                                         |
| 28 | Executive dashboard (live)                              | **Да**       | Требование инвестора (Артефакт 2)      | MVP                                                              |
| 29 | Тёмная тема                                             | Нет          | Не в MVP                               | Не планируется                                                   |

**Итого в MVP: 8** (строки 1, 2, 8, 11, 18, 25, 26, 28). Остальные 21 — отложены/сокращены.

## Критерий отбора

1. **MVP definition** из `Materials-for-the-project-work.txt` — обязателен.
2. **Customer-facing core buyer journey** — приоритет (Артефакт 1).
3. **Legal / compliance** — блокер или нет; если риск — не в MVP.
4. **8 недель / 6 контракторов / $5k** — влезает или нет.
5. **Партнёрская зависимость** — если партнёр не готов к 15.10 — не в MVP.
6. **Инвестор / маркетинг** — прямые требования (live dashboard, app store, deep links) — в MVP.
