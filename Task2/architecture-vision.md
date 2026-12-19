# Architecture Vision — Africa Delivery

> Task 2. Документ до трёх страниц. Сводит воедино Task1 и ADR-001.

## 1. Purpose & scope

Africa Delivery — мультикатегорийный маркетплейс в Африке. MVP — 15 октября 2026: Нигерия и Кения, каталог 5 000 SKU от
100 продавцов, заказ с оплатой M-Pesa и Flutterwave, SMS/мессенджеры, простой ЛК покупателя, базовая аналитика для CEO.
Через год — 5 стран, B2B, >1 млн пользователей. Через три года — 12–15 стран, 40% рынка.

Документ фиксирует архитектурное видение, принципы, target state, ключевые решения и roadmap. Детали — в Task1 и
ADR-001.

## 2. Business context

- **Рынок:** 1,4 млрд человек, ~700 млн смартфонных пользователей; >60% трафика — мобильный 3G/4G; нестабильное
  покрытие; USSD/SMS для сельских зон; нет нормальной адресной системы.
- **Платежи:** M-Pesa, Flutterwave, Paystack; карты ~20%; нужна лицензия → партнёрская модель.
- **Логистика:** своей ИТ-инфраструктуры нет → Sendbox (Нигерия), Sendy (Кения) через API.
- **Продавцы:** МСП, часть без интернета, работают через WhatsApp/USSD.
- **Конкуренты:** Jumia, Takealot.
- **Регуляторика:** NDPR (Нигерия) — локальное хранение PII, маскирование; POPIA (ЮАР) — consent management, запрет
  рекламы без согласия; KICA/DPA (Кения) — блокировка нелегального контента, требования к платёжным данным.
- **Стейкхолдеры:** Орлов (инвестор, финальное решение), Вебер (CFO, финансовое вето), Менон (CTO, техническое вето в
  пределах бюджета), Нвосу/регуляторы (юридическое вето), Алмейда (маркетинг, оплаченные обязательства), Лефевр (CEO,
  продуктовый скоуп). Детали — Task1 `stakeholder-matrix.md`.

## 3. Architecture principles

1. **Time-to-market важнее идеального target state.** 15 октября non-negotiable; MVP — тонкая сквозная работающая
   система.
2. **Бюджет — hard constraint.** $5 000/мес на облако; любая строка >$500/мес — письменное согласование CFO.
3. **Late binding.** Не фиксировать микросервисы, Oracle, multi-cloud, multi-region active-active до подтверждённой
   нагрузки и одобрения бюджета.
4. **API-first и anti-corruption layer.** Партнёры (платежи, логистика, SMS, WhatsApp) изолированы; замена партнёра не
   переписывает ядро.
5. **Data residency by design.** Нигерийские PII — в стране; Франкфурт — только fallback с маскированием/CMEK и после
   письменного заключения юриста.
6. **Consent by design.** Купленная SMS-база 410k не используется без consent/legal clearance; POPIA/NDPR соблюдаются.
7. **Mobile-first, 3G-aware.** Кеш контента, WebP, лёгкие страницы, p95 <2 сек до первого товара.
8. **Observability с первого дня.** OpenTelemetry, метрики, логи, трейсы; SLO-мониторинг.
9. **GitOps, декларативность.** ArgoCD, без ручных изменений.
10. **Обратимость.** Каждое решение имеет точку пересмотра и триггер.

## 4. Target state

### MVP (15 октября 2026)

- **Стиль:** modular monolith на Go (ADR-001).
- **Модули:** Catalog, Ordering, Payments, Notifications, Fulfillment, Seller, Identity.
- **БД:** PostgreSQL managed.
- **Очередь:** managed queue (SQS/RabbitMQ).
- **Деплой:** контейнеры на managed Kubernetes/container runtime, один регион + warm standby (DR).
- **Платежи:** Flutterwave, M-Pesa, Paystack через anti-corruption layer.
- **Логистика:** Sendbox (Нигерия), Sendy (Кения) через anti-corruption layer.
- **Уведомления:** SMS-шлюз, WhatsApp Business API, push (APNs/FCM).
- **Мобильное приложение:** React Native / PWA; deep links из рекламы; app store listings до 1 октября.
- **Аналитика:** базовая для CEO; live dashboard на запуск (регистрации, заказы, выручка, обновление раз в минуту).
- **Data residency:** нигерийские PII — в стране; кенийские — локальная копия; ЮАР — POPIA consent.
- **SLO:** 99,9%–99,95% на MVP; целевой 99,99% — post-MVP с документированным gap.
- **Стоимость:** $4,0k/мес облака, 6 контракторов, 5-летний TCO ex-транзакций $6,54M.

### 12 месяцев

- 5 стран, B2B, >1 млн пользователей.
- ЛК продавца с аналитикой; track & trace; возвраты; антифрод на ПВЗ с видеофиксацией (после юридической проверки).
- Локализация: английский, французский, суахили, хауса, йорука.
- Триггеры пересмотра ADR-001: 500k активных пользователей, 2M заказов/квартал, команда >10.

### 3 года

- 12–15 стран, 40% рынка.
- Микросервисы/event-driven при подтверждённой нагрузке; Kafka; multi-region active-active; 99,99%, RPO 0.
- Собственный логистический движок и платёжная оркестрация — при доказанной экономике.
- CNCF-сертификация.

## 5. Key decisions & rationale

| Решение                               | Rationale                                                                     | ADR              |
|---------------------------------------|-------------------------------------------------------------------------------|------------------|
| Modular Monolith                      | 8 недель, $4,0k/мес, 6 человек; TCO в 3 раза ниже микросервисов; late binding | ADR-001          |
| Go                                    | Позиция CTO; единый язык; производительность; команда                         | ADR-001          |
| PostgreSQL, не Oracle                 | CFO: enterprise-лицензии — отказ; PostgreSQL managed в пределах $5k           | ADR-001          |
| Managed services в пределах $5k       | Баланс CTO (cloud native) и CFO (бюджет); меньше SRE                          | ADR-001          |
| Один регион + warm standby            | MVP; 99,9%–99,95%; multi-region — post-MVP                                    | ADR-001          |
| Партнёрские платежи                   | Юрист: лицензия в срок нереалистична; anti-corruption layer                   | ADR-001, ADR-004 |
| Партнёрская логистика                 | Своя логистика — 6 мес/4 инженера; MVP — 8 недель; anti-corruption layer      | ADR-001          |
| Data residency by jurisdiction        | NDPR/POPIA/KICA; инвестор: данные в стране; Франкфурт — только fallback       | ADR-003          |
| Consent by design                     | POPIA/NDPR; купленная SMS-база 410k — риск                                    | ADR-003          |
| Кеширование: CDN → Redis → in-process | p95 < 2 сек до первого товара; TTL и инвалидация                              | ADR-002          |
| Late binding                          | Триггеры пересмотра: 500k пользователей, 2M заказов/квартал, команда >10      | ADR-001          |

## 6. Constraints & assumptions

**Constraints:** 15
октября; $5 000/мес; 6 контракторов; headcount frozen; без годовых предоплат; без enterprise-лицензий; партнёрские платежи/логистика; NDPR/POPIA/KICA; 3G/4G; USSD/SMS; нет сотрудников с локального рынка; PM уволился; реклама $
180k оплачена.

**Assumptions:** $5k — hard ceiling; 99,99% — target с gap на MVP; нигерийские PII не во Франкфурте до заключения; платежи/логистика — партнёры; MVP — core buyer journey; Oracle не используется; managed services в пределах $
5k; SMS-база 410k не используется без consent.

## 7. Risks

| Риск                             | Митигация                                                                           |
|----------------------------------|-------------------------------------------------------------------------------------|
| Срыв 15 октября                  | Modular monolith; MVP scope; late binding; ежедневный контроль                      |
| Бюджет не выдерживает 10M/99,99% | $5k hard; документированный gap; триггеры пересмотра                                |
| Data residency                   | Нигерийские PII в стране; Франкфурт — fallback после юриста; CMEK; geo-restrictions |
| Consent на SMS-базу 410k         | Не использовать без legal clearance; opt-in; push/in-app                            |
| Комиссии >2,5% GMV               | Моделировать 2,5%; negotiated rates; routing; пересмотр тарифов                     |
| Single point of failure          | Warm standby; DR-учения; SLO-мониторинг                                             |
| Требования CTO выше возможностей | ADR-001 с числами; триггеры; пересмотр при достижении                               |
| Покрытие логистических партнёров | Anti-corruption layer; альтернативные партнёры; SLA                                 |
| Легальность видеофиксации в ПВЗ  | Юридическая проверка до реализации; post-MVP                                        |
| Нет локальной экспертизы         | Найм/консультанты с локального рынка; воркшопы с продавцами                         |

## 8. Roadmap

- **Недели 1–2:** команда, окружения, CI/CD, ArgoCD, OTel, PostgreSQL, managed queue, каркас модулей.
- **Недели 2–4:** Catalog, Identity, Seller onboarding (WhatsApp/USSD/web), Ordering.
- **Недели 4–6:** Payments (Flutterwave, M-Pesa, Paystack), Notifications (SMS, WhatsApp, push), Fulfillment (Sendbox,
  Sendy).
- **Недели 6–7:** мобильное приложение (React Native/PWA), deep links, app store listings до 1 октября.
- **Неделя 7–8:** аналитика для CEO, live dashboard, нагрузочные тесты, DR-учения, security/pen-test.
- **15 октября:** запуск.
- **Post-MVP:** возвраты, track & trace, ЛК продавца с аналитикой, антифрод, локализация, B2B, 5 стран.
- **Триггеры пересмотра:** 500k активных пользователей, 2M заказов/квартал, команда >10 → пересмотр ADR-001.

## 9. Success metrics

- Запуск 15 октября; 100 продавцов / 5 000 SKU.
- Успешный платёж M-Pesa/Flutterwave; SMS/WhatsApp доставлены.
- p95 <2 сек до первого товара; crash-free sessions.
- Отсутствие звонка министра по data residency.
- Стоимость заказа в рамках TCO; $5k/мес не превышен.
- SLO 99,9%–99,95% на MVP; gap до 99,99% документирован.
- Live dashboard обновляется раз в минуту; инвестор видит.