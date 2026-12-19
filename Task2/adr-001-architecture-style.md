# ADR-001: Architecture Style — Modular Monolith for MVP

- **Status:** Accepted
- **Date:** 2026-08-12
- **Deciders:** Solution Architect (author), CTO (consulted), CFO (budget veto), CEO (product), Investor (final)
- **Related:** Task1 [`contradictions.md`](./../Task1/contradictions.md) (C-01…C-10), Task1 [
  `architecture-canvas.md`](./../Task1/architecture-canvas.md), [`options-comparison.md`](./options-comparison.md), [
  `tco-model-summary.md`](./tco-model-summary.md), [`tco-model.xlsx`](./tco-model.xlsx)

## Context

Africa Delivery запускается 15 октября 2026 в Нигерии и Кении. MVP: каталог 5 000 SKU от 100 продавцов, M-Pesa и
Flutterwave, SMS/мессенджеры, простой ЛК покупателя, базовая аналитика для CEO. Через год — 5 стран, B2B, >1 млн
пользователей; через три — 12–15 стран, 40% рынка.

Входные материалы взаимоисключающи (Task1 `contradictions.md`):

- **C-01:** CFO — $5k/мес; TCO-шаблон — $9k.
- **C-02:** CTO — 10M пользователей, 40–50 микросервисов, multi-cluster Kubernetes, Istio, Kafka, Oracle, multi-cloud,
  active-active, RPO 0, 99,99%; CFO — 6 контракторов, $5k, headcount frozen; срок — 8 недель.
- **C-03:** Oracle vs запрет enterprise-лицензий.
- **C-04:** build-not-buy логистики/платежей vs партнёрская модель (юрист: лицензия нереалистична).
- **C-05:** запрет managed-сервисов vs бюджет и 6 контракторов.

Нужен стиль, который: реализуем за 8 недель шестью контракторами; укладывается в $5k/мес; не закрывает путь к 10M и
99,99%; проходит юридические ограничения; принимается всеми стейкхолдерами.

## Decision drivers

- Time-to-market: 15 октября non-negotiable.
- Стоимость: $5k/мес hard; 5-летний TCO; стоимость заказа.
- Команда: 6 контракторов, headcount frozen.
- Доступность: целевой SLO 99,99%; на MVP — документированный gap.
- Compliance: NDPR/POPIA/KICA, data residency, consent.
- Обратимость: late binding; минимальный point of no return.

## Options considered

- **Option A — Modular Monolith (Go, PostgreSQL managed, managed queue, 1 регион + warm standby, партнёры).** 5-летний
  TCO ex-транзакций **$6,5M**; стоимость заказа год 2 **$0,48**; 8 недель, 6 человек, **$4,0k/мес** облака.
- **Option B — SOA (6–8 сервисов).** TCO **$9,2M**; стоимость заказа **$0,59**; 12–16 недель, 8 человек, $6,6k/мес. Не
  влезает в headcount и бюджет без согласования CFO.
- **Option C — Microservices / CTO vision (40–50 сервисов, Oracle, multi-region active-active, RPO 0).** TCO
  **$20,2M**; стоимость заказа **$1,39**; 6+ месяцев, 12+ человек, $15,2k/мес. Не реализуемо к 15 октября, кратно
  превышает бюджет.

Детали — в [`options-comparison.md`](./options-comparison.md).

## Decision

**Выбран Option A — Modular Monolith.**

- **Язык:** Go (принято из позиции CTO).
- **БД:** PostgreSQL managed; Oracle не используется (C-03).
- **Деплой:** managed Kubernetes/container runtime; один регион + warm standby; multi-region active-active — post-MVP.
- **Очередь:** managed queue; Kafka — post-MVP при подтверждённой нагрузке.
- **Платежи и логистика:** партнёры (Flutterwave, M-Pesa, Paystack; Sendbox, Sendy) через anti-corruption layer (C-04).
- **Данные:** нигерийские PII — в стране (local provider); Франкфурт — только fallback с CMEK после заключения юриста.
- **Мобильное приложение:** React Native / PWA; native iOS/Android — post-MVP.
- **Наблюдаемость:** OpenTelemetry + managed Prometheus/Grafana/Loki в пределах $5k.
- **GitOps:** ArgoCD; декларативно.

**Явно откладывается (late binding):**

- Микросервисы 40–50 шт. — до триггера: >500k активных пользователей, >2M заказов/квартал, или команда >10.
- Oracle — до одобрения CFO по TCO; по умолчанию отказ.
- Multi-region active-active, RPO 0, 99,99% — post-MVP; на MVP 99,9%–99,95% с документированным gap.
- Kafka, multi-cloud, build-not-buy, CNCF-сертификация — post-MVP.
- BNPL, крипто-лояльность, B2B, live-stream, ML-антифрод, видеофиксация ПВЗ — post-MVP.

## Consequences

**Positive:**

- Укладывается в 15 октября: 8 недель, 6 человек, $4,0k/мес облака.
- TCO ex-транзакций в 1,4 раза ниже SOA и в 3 раза ниже микросервисов; стоимость заказа год 2 — $0,48 против $0,59 и $
  1,39.
- Минимальный point of no return: модули выделяются в сервисы по мере роста; API-first + anti-corruption layer сохраняют
  возможность миграции.
- Соответствие бюджету CFO и headcount freeze.
- Юридическая реализуемость: партнёрские платежи и логистика, локальное хранение NG PII, consent-модель.
- Принятие позиции CTO частично: Go, PostgreSQL, Kubernetes, OTel, ArgoCD, API-first, CNCF-ready.

**Negative:**

- **Oracle не используется.** Митигация: PostgreSQL — проверенная альтернатива; возврат к Oracle через ADR с TCO и
  одобрением CFO.
- **40–50 микросервисов не строятся.** Митигация: modular monolith с чёткими границами модулей; триггеры выделения
  сервисов зафиксированы.
- **Multi-region active-active и RPO 0 не реализуются на MVP; 99,99% не гарантируется.** Митигация: warm standby,
  DR-учения, мониторинг SLO, план пересмотра при 500k пользователей.
- **Build-not-buy не реализуется на MVP.** Митигация: anti-corruption layer сохраняет возможность замены партнёра на
  собственный движок.
- **Стоимость заказа год 1 высокая ($2,14)** — нормально для ранней стадии; к году 2 падает до $0,48.
- **Транзакционные расходы ~3% GMV** (пример TCO) превышают порог CFO <2,5% (C-09). Митигация: negotiated rates,
  routing, pass-through; не принимать 3% как данность.

**Follow-up:**

- **Точка пересмотра ADR-001:** 500k активных пользователей, 2M заказов/квартал или команда >10.
- **Связанные ADR:** ADR-002 (caching), ADR-003 (data residency), ADR-004 (payment provider).
- **TCO-модель:** [`tco-model.xlsx`](./tco-model.xlsx), лист `A_Modular_Monolith`.

## References

- Task1 [`contradictions.md`](./../Task1/contradictions.md) C-01…C-10
- Task1 [`architecture-canvas.md`](./../Task1/architecture-canvas.md)
- [`options-comparison.md`](./options-comparison.md)
- [`tco-model-summary.md`](./tco-model-summary.md)
- Артефакты 1, 3, 5, 6, 7
- Шаблон TCO, `Data_Residency_Map_RU.md`