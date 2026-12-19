# ADR-004: Payment Provider Strategy

- **Status:** Accepted
- **Date:** 2026-09-02
- **Deciders:** Solution Architect (author), CFO (commission veto), CTO (technical), CEO (product), Legal (licensing)
- **Related:**
    - Task1 [`contradictions.md`](./../Task1/contradictions.md): **C-04** (build-not-buy платежей vs партнёрская
      модель), **C-09** (комиссия < 2,5% GMV vs ~3% в примере TCO)
    - Task2 [`adr-001-architecture-style.md`](./../Task2/adr-001-architecture-style.md)
    - Task4 [`adr-003-data-residency.md`](./../Task4/adr-003-data-residency.md)
    - [`capability-map.md`](./capability-map.md)
    - Артефакт 3 (legal letter: лицензия нереалистична), Артефакт 6 (CFO: ≤ 2,5% all-in), Артефакт 1/7 (инвестор:
      same-day payout)

## Context

Africa Delivery запускается 15 октября в Нигерии и Кении. Нужно принимать платежи от покупателей и выплачивать продавцам
(same-day — требование инвестора, Артефакт 1/7). Лицензия на приём платежей в срок нереалистична (Артефакт 3) →
партнёрская модель. CFO: комиссия **≤ 2,5% GMV all-in**, включая FX (Артефакт 6). CTO настаивает на собственной
платёжной оркестрации (Артефакт 5), но это требует лицензии/партнёрства и не помещается в 8 недель.

**География:**

- **M-Pesa** — Кения (Safaricom), также Танзания, Мозамбик, ДРК, Лесото, Гана; доминирует в KE.
- **Flutterwave** — Нигерия, Кения, ЮАР, Гана, Уганда, Танзания; широкое покрытие Африки.
- **Paystack** — Нигерия (Stripe-owned); карты, банковские переводы, USSD.

**Комиссии (публичные, 2026):**

- M-Pesa: ~1–3% в зависимости от типа (paybill/till); B2C payouts — отдельный тариф.
- Flutterwave: ~1,4% local card; ~3,8% international; bank transfer — фикс; M-Pesa — по тарифу.
- Paystack: 1,5% + ₦100 (capped ₦2 000) local; 3,9% international.

## Decision drivers

- **Комиссия ≤ 2,5% GMV all-in** (CFO).
- **География:** NG + KE на MVP; SA — месяц 6.
- **Same-day payout продавцам** (инвестор).
- **Лицензия:** партнёрская модель (Артефакт 3).
- **Time-to-market:** 15 октября.
- **Data residency:** платёжные данные — in-country для NG (Task4 ADR-003).
- **Reversibility:** anti-corruption layer; смена партнёра без переписывания.
- **Budget:** $5k/мес; комиссии — pass-through, но unit-экономика зависит от них.

## Options considered

- **Option A — Собственная платёжная оркестрация + лицензия.** CTO-позиция. Лицензия нереалистична в срок (Артефакт 3);
  6+ месяцев; не в 8 недель. **Отклонено для MVP.**
- **Option B — Один провайдер (Flutterwave) для NG + KE.** Просто, но single point of failure; комиссия может быть >
  2,5%; нет fallback. **Отклонено как единственный.**
- **Option C — Партнёрская модель с routing: Flutterwave + M-Pesa (MVP), + Paystack (месяц 6), anti-corruption layer,
  negotiated rates.** Принято.
- **Option D — Paystack как primary для NG + M-Pesa для KE.** Paystack — только NG; нет KE. **Отклонено как
  единственный.**

## Decision

**Принята Option C — партнёрская модель с routing и anti-corruption layer.**

### MVP (15 октября)

| Страна      | Провайдер                        | Назначение                        | Комиссия (target)  |
|-------------|----------------------------------|-----------------------------------|--------------------|
| **Кения**   | **M-Pesa** (primary)             | Мобильные деньги; доминирует в KE | ~1–2% (negotiated) |
| **Кения**   | **Flutterwave** (fallback)       | Карты, bank transfer              | ~1,4–3,8%          |
| **Нигерия** | **Flutterwave** (primary)        | Карты, bank transfer, M-Pesa-like | ~1,4–3,8%          |
| **Нигерия** | **Paystack** (fallback, месяц 6) | Карты, bank transfer, USSD        | ~1,5% + ₦100       |

### Routing

- **По стране:** KE → M-Pesa primary, Flutterwave fallback; NG → Flutterwave primary, Paystack fallback (месяц 6).
- **По методу:** mobile money → M-Pesa; card → Flutterwave/Paystack; bank transfer → Flutterwave/Paystack.
- **По стоимости:** routing по фактической комиссии; при > 2,5% — переключение на альтернативу.
- **По доступности:** circuit breaker; fallback при сбое.

### Anti-corruption layer

- Единый интерфейс `PaymentProvider`; адаптеры для M-Pesa, Flutterwave, Paystack.
- Идемпотентность; retry с backoff; circuit breaker.
- Webhook-обработка; reconciliation.
- Смена партнёра — новый адаптер, без переписывания ядра.

### Same-day payout продавцам

- Через партнёра (Flutterwave/M-Pesa B2C); отдельный тариф.
- Требование инвестора (Артефакт 1/7); проверить с партнёром SLA и стоимость.
- Если стоимость > 2,5% all-in — пересмотр с CFO; возможно, pass-through или ограничение по сумме.

### Комиссия ≤ 2,5% GMV — как достигаем

1. **Negotiated rates:** объём MVP (300k заказов/год, GMV $7,5M) — основание для переговоров; target ≤ 2,5% all-in.
2. **Routing:** выбор провайдера по фактической комиссии; fallback.
3. **Pass-through:** если фактическая комиссия > 2,5% — пересмотр тарифов для продавцов/покупателей; согласование с CFO.
4. **Мониторинг:** фактическая комиссия по провайдеру/стране/методу; алерт при > 2,5%.
5. **Триггер:** если за месяц фактическая комиссия > 2,5% — пересмотр ADR-004; эскалация к CFO.

### Data residency

- Платёжные данные — in-country для NG (Task4 ADR-003); KE — serving copy.
- Партнёрские API — через anti-corruption layer; PII маскируется.
- Токенизация: мы храним только token/ref/last4; не храним полные реквизиты.

## Consequences

### Positive

- **Проходит лицензионное требование** (Артефакт 3) — партнёрская модель.
- **География:** M-Pesa (KE) + Flutterwave (NG/KE) + Paystack (NG, месяц 6).
- **Fallback:** circuit breaker + альтернативный провайдер.
- **Anti-corruption layer:** смена партнёра без переписывания.
- **Комиссия:** negotiated rates + routing + pass-through; target ≤ 2,5%.
- **Same-day payout:** через партнёра.
- **Data residency:** in-country для NG.

### Negative

- **Зависимость от партнёров:** сбой партнёра — риск; митигация fallback.
- **Комиссия может быть > 2,5%:** публичные тарифы 1,4–3,8%; negotiated rates не гарантированы; митигация
  routing/pass-through.
- **Same-day payout:** стоимость и SLA партнёра; может быть > 2,5% all-in.
- **Собственная оркестрация не строится:** CTO-позиция отклонена для MVP; anti-corruption layer сохраняет возможность
  post-MVP.
- **Reconciliation:** ручная + автоматическая; зависит от партнёрских отчётов.

### Neutral / Follow-up

- **Триггер пересмотра:** фактическая комиссия > 2,5% за месяц; партнёрский сбой > 5 мин; рост GMV > $50M.
- **Paystack** — добавить в месяц 6 (NG).
- **BNPL / wallet** — месяц 12; отдельный ADR.
- **Собственная оркестрация** — post-MVP при доказанной экономике; anti-corruption layer готов.

## References

- Task2 [`adr-001-architecture-style.md`](./../Task2/adr-001-architecture-style.md)
- Task4 [`adr-003-data-residency.md`](./../Task4/adr-003-data-residency.md)
- [`capability-map.md`](./capability-map.md)
- Артефакт 3 (legal letter), Артефакт 6 (CFO letter), Артефакт 5 (CTO letter), Артефакт 1/7 (investor)