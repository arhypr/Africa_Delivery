# ADR-001: Architecture Style — Modular Monolith for MVP

- **Status:** Accepted
- **Date:** 2026-08-12
- **Deciders:** Solution Architect (author), CTO (consulted), CFO (budget veto), CEO (product), Investor (final)
- **Supersedes:** none
- **Related:** Task1 `contradictions.md` (C-01…C-10), Task1 `architecture-canvas.md`, `options-comparison.md`

## Context

Africa Delivery запускается 15 октября 2026 в Нигерии и Кении с MVP: каталог 5 000 SKU от 100 продавцов, заказ с оплатой
через M-Pesa и Flutterwave, SMS/мессенджеры, простой ЛК покупателя, базовая аналитика для CEO. Через год — 5 стран,
B2B, >1 млн пользователей. Через три года — 12–15 стран, 40% рынка.

Входные материалы содержат взаимоисключающие требования (Task1 `contradictions.md`):

- CTO требует 10 млн пользователей с первого дня, 40–50 микросервисов, Kubernetes multi-cluster, Istio, Kafka, Oracle,
  multi-cloud, active-active, RPO 0, 99,99%, build-not-buy (Артефакт 5).
- CFO фиксирует $5 000/мес на облако, headcount frozen at 6 контракторов, запрет годовых предоплат и enterprise-лицензий
  (Артефакт 6).
- Инвестор требует запуск 15 октября, «не падать», данные в стране, продавцам платить в тот же день (Артефакты 1, 7).
- Юрист предупреждает: лицензия на платежи в срок нереалистична, рекомендована партнёрская модель; data residency
  требует локализации; не финализировать архитектуру до заключения (Артефакт 3).

Эти требования физически несовместимы одновременно. Нужен стиль, который:

1. реализуем за 8 недель шестью контракторами;
2. укладывается в $5k/мес;
3. не закрывает путь к 10M и 99,99% в будущем;
4. проходит юридические ограничения;
5. принимается всеми четырьмя стейкхолдерами.

## Decision drivers

- Time-to-market: 15 октября non-negotiable.
- Стоимость: $5k/мес hard ceiling; TCO 5 лет; стоимость заказа.
- Команда: 6 контракторов, headcount frozen.
- Доступность: целевой SLO 99,99%; допустим документированный gap на MVP.
- Compliance: NDPR/POPIA/KICA, data residency, consent.
- Масштабируемость: путь к 10M без переписывания с нуля.
- Обратимость: late binding, point of no return минимален.

## Options considered

- **Option A — Modular Monolith.** Одно деплоймент-юнито на Go, модули
  Catalog/Ordering/Payments/Notifications/Fulfillment/Seller/Identity, PostgreSQL managed, managed queue, один регион +
  warm standby, партнёрские API. 5-летний TCO ex-транзакций: **$6,54M** (с contingency). Стоимость заказа год 2: **$
  0,48**. 8 недель, 6 человек, $4,0k/мес облака.
- **Option B — SOA (6–8 сервисов).** 5-летний TCO ex-транзакций: **$9,23M**. Стоимость заказа год 2: **$0,59**. 12–16
  недель, 8 человек, $6,6k/мес облака. Не укладывается в headcount и бюджет без согласования CFO.
- **Option C — Microservices / Cloud Native (CTO vision).** 5-летний TCO ex-транзакций: **$20,18M** (включая Oracle ~$
  0,6M и multi-region). Стоимость заказа год 2: **$1,39**. 6+ месяцев, 12+ человек, $15,2k/мес облака. Не реализуемо к
  15 октября, кратно превышает бюджет, требует найма вне headcount freeze.

Полное сравнение — в [`options-comparison.md`](./options-comparison.md).

## Decision

**Выбран Option A — Modular Monolith.**

Конкретно:

- **Язык:** Go для всех сервисов и модулей (принято из позиции CTO; Артефакт 5).
- **БД:** PostgreSQL (managed) как транзакционное ядро. Oracle не используется (см. Consequences).
- **Деплой:** контейнеры на managed Kubernetes/container runtime в одном регионе + warm standby в другом регионе (DR).
  Multi-region active-active — post-MVP.
- **Очередь:** managed queue (SQS/RabbitMQ) для асинхронных операций; Kafka — post-MVP при подтверждённой нагрузке.
- **Платежи:** партнёрская модель — Flutterwave, M-Pesa, Paystack через anti-corruption layer; собственная оркестрация —
  post-MVP.
- **Логистика:** партнёрская модель — Sendbox (Нигерия), Sendy (Кения) через anti-corruption layer; собственный
  логистический движок — post-MVP.
- **Данные:** нигерийские PII — в стране (local provider/on-prem/партнёр); Франкфурт — только как fallback с
  маскированием и CMEK и только после письменного заключения юриста.
- **Мобильное приложение:** React Native / PWA для MVP; native iOS/Android — post-MVP.
- **Observability:** OpenTelemetry + managed Prometheus/Grafana/Loki в пределах $5k.
- **GitOps:** ArgoCD, декларативно, без ручных изменений.
- **CNCF-ready:** Kubernetes, OTel, ArgoCD — с первого дня; полная CNCF-сертификация — post-MVP.
- **Партнёрские SMS/WhatsApp:** SMS-шлюз и WhatsApp Business API; купленная база 410k не используется без consent/legal
  clearance.

**Что явно откладывается (late binding):**

- Микросервисы 40–50 шт. — до триггера: >500k активных пользователей или >2M заказов/квартал или команда >10 человек.
- Oracle — до подтверждённой необходимости и одобрения CFO по TCO; по умолчанию — отказ.
- Multi-region active-active, RPO 0, 99,99% — до post-MVP; на MVP — 99,9%–99,95% с документированным gap.
- Kafka как backbone — до подтверждённой нагрузки; на MVP — managed queue.
- Multi-cloud — до post-MVP; на MVP — один cloud с portability (no proprietary lock-in).
- Build-not-buy для логистики и платёжной оркестрации — до post-MVP и доказанной экономики.
- BNPL, крипто-лояльность, B2B, динамическое ценообразование, live-stream, видеофиксация ПВЗ, ML-антифрод — post-MVP.
- Полная CNCF-сертификация — post-MVP.

## Consequences

### Positive

- **Укладывается в 15 октября:** 8 недель, 6 человек, $4,0k/мес облака — в пределах $5k.
- **TCO в 1,4 раза ниже SOA и в 3 раза ниже микросервисов** (ex-транзакций).
- **Стоимость заказа год 2 — $0,48** против $0,59 и $1,39.
- **Минимальный point of no return:** модули внутри монолита можно выделять в сервисы по мере роста; API-first и
  anti-corruption layer для партнёров сохраняют возможность миграции.
- **Соответствие бюджету CFO** без запроса исключений.
- **Соответствие headcount freeze:** 6 человек.
- **Юридическая реализуемость:** партнёрские платежи и логистика, локальное хранение нигерийских PII, consent-модель.
- **Принятие позиции CTO частично:** Go, PostgreSQL, Kubernetes, OTel, ArgoCD, API-first, CNCF-ready.

### Negative

- **Oracle не используется.** CTO имел шестилетний опыт эксплуатации Oracle под нагрузкой; PostgreSQL требует другого
  опыта. Митигация: PostgreSQL — проверенная альтернатива; при доказанной необходимости Oracle возвращается через ADR с
  TCO и одобрением CFO.
- **40–50 микросервисов не строятся.** CTO считает, что это правильный target state. Митигация: modular monolith с
  чёткими границами модулей; триггеры выделения сервисов зафиксированы; ADR пересматривается при достижении триггеров.
- **Multi-region active-active и RPO 0 не реализуются на MVP.** 99,99% не гарантируется на MVP; документированный gap —
  99,9%–99,95%. Митигация: warm standby, регулярные DR-учения, мониторинг SLO, план пересмотра при приближении к 500k
  пользователей.
- **Build-not-buy не реализуется на MVP.** CTO считает, что собственный логистический движок — защищаемая часть бизнеса.
  Митигация: anti-corruption layer сохраняет возможность замены партнёра на собственный движок без переписывания;
  экономика пересматривается post-MVP.
- **Kafka не используется как backbone на MVP.** Митигация: managed queue покрывает MVP-нагрузку; Kafka — post-MVP при
  подтверждённой нагрузке.
- **Multi-cloud не реализуется на MVP.** Митигация: один cloud с portability; никаких proprietary lock-in; on-prem
  остаётся опцией для нигерийских данных.
- **Полная CNCF-сертификация откладывается.** Митигация: Kubernetes, OTel, ArgoCD с первого дня; сертификация —
  post-MVP.
- **Стоимость заказа год 1 высокая
  ($2,14)** — это нормально для ранней стадии: команда доминирует в затратах, объём заказов ещё мал. К году 2 стоимость заказа падает до $
  0,48.
- **Транзакционные расходы ~3% GMV** (пример TCO) превышают порог CFO <2,5%. Митигация: моделировать 2,5%; negotiated
  rates; routing; пересмотр тарифов; не принимать 3% как данность.

### Neutral / Follow-up

- **Точка пересмотра ADR-001:** 500k активных пользователей, 2M заказов/квартал или команда >10 человек — пересмотреть
  стиль (выделение сервисов, Kafka, multi-region, Oracle).
- **Связанные ADR:** ADR-002 (cloud и data residency), ADR-003 (платежи partner vs build), ADR-004 (логистика partner vs
  build), ADR-005 (данные и consent).
- **TCO-модель:** [`tco-model.xlsx`](./tco-model.xlsx), лист `A_Modular_Monolith`.

## References

- Task1 [`contradictions.md`](./../Task1/contradictions.md), C-01…C-10
- Task1 [`architecture-canvas.md`](./../Task1/architecture-canvas.md)
- [`options-comparison.md`](./options-comparison.md)
- Артефакт 5 (CTO letter), Артефакт 6 (CFO letter), Артефакт 3 (legal letter), Артефакт 1 (investor call), Артефакт 7
  (investor note)
- Шаблон TCO, `Data_Residency_Map_RU.md`