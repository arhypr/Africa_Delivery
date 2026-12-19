# ADR-003: Data Residency Strategy

- **Status:** Accepted (provisional, subject to legal clearance in 4–6 weeks)
- **Date:** 2026-08-26
- **Deciders:** Solution Architect (author), CTO (consulted), CFO (budget), CEO (product), external counsel (consulted,
  preliminary)
- **Related:**
    - Task1 [`contradictions.md`](./../Task1/contradictions.md): **C-07** (инвестор: «данные в стране» vs Data Residency
      Map: Франкфурт для NG financial data), **C-08** (маркетинг: SMS по купленной базе 410k vs POPIA s69 / NDPA)
    - Task1 [`open-questions.md`](./../Task1/open-questions.md): **Q-04** (юрист: residency, consent, retention —
      заключение через 4–6 недель)
    - Task2 [`adr-001-architecture-style.md`](./../Task2/adr-001-architecture-style.md) (модульный монолит;
      anti-corruption layer; один регион + warm standby)
    - [`regulatory-analysis.md`](./regulatory-analysis.md) (что известно точно / что предположение по NG, KE, SA)
    - [`data-residency-map.md`](./data-residency-map.md) (категория → страна → хранение → обработка → основание → мера)
    - [`cloud-regions-comparison.md`](./cloud-regions-comparison.md) (AWS af-south-1, GCP africa-south1, Azure SA North,
      локальный NG Tier III)
    - [`reversibility-plan.md`](./reversibility-plan.md) (что делаем сейчас vs что пересматриваем через 4–6 недель;
      триггеры и стоимость изменения)
    - Task3 [`nfr-registry.md`](./../Task3/nfr-registry.md): **NFR-17** (NDPR in-country), **NFR-18** (POPIA consent),
      **NFR-19** (KICA/DPA breach 48/72 ч)
    - Task3 [`fmea.md`](./../Task3/fmea.md): **F-11** (потеря региона), **F-14** (кеш-инвалидация), **F-01** (БД
      primary)
    - Артефакт 3 (legal letter: NDPR/POPIA/KICA, «не финализировать архитектуру»), Артефакт 1/7 (инвестор: «данные в
      стране», «звонок министра»), Артефакт 6 (CFO: $5k/мес)
    - `Data_Residency_Map_RU.md` (шаблон; гипотеза, не юридическое заключение)

## Context

Africa Delivery запускается 15 октября 2026 в Нигерии и Кении. NDPR/NDPA требует локального хостинга для
subscriber/consumer data и financial data; National Cloud Policy 2025 — in-country hosting для sensitive financial
data[reference:72][reference:73]. Kenya DPA 2019 требует serving copy в Кении для strategic interest data;
payment-adjacent — строже[reference:74]. POPIA s69 запрещает direct marketing по купленной базе без opt-in; s72
ограничивает transborder[reference:75].

Юрист дал **предварительное** заключение и предупредил не финализировать архитектуру до получения деталей через 4–6
недель (Артефакт 3). Дедлайн 15 октября не двигается (Артефакт 1/7). CFO: $5 000/мес, 6 контракторов (Артефакт 6).

**Ключевой вопрос:** как запуститься 15 октября, не нарушая известных требований, и пережить уточнение через 4–6 недель
без переписывания системы?

## Decision drivers

- **Compliance:** NDPR/NDPA, Kenya DPA, POPIA — известные требования.
- **Time-to-market:** 15 октября.
- **Budget:** $5k/мес.
- **Reversibility:** решение должно быть обратимым после заключения юриста.
- **Data sovereignty:** инвестор требует «данные в стране» (Артефакт 1/7).
- **Operational simplicity:** 6 контракторов.

## Options considered

- **Option A — Single hyperscaler (AWS af-south-1).** Просто, но **не проходит NDPR** для нигерийских PII; Kenya serving
  copy не обеспечена. Отклонено.
- **Option B — GCP africa-south1 как primary.** Удобен для MVP, но один регион, нет Нигерии; **не проходит NDPR**.
  Отклонено.
- **Option C — Гибрид: локальный нигерийский Tier III + AWS af-south-1 + кенийская serving copy.** Проходит известные
  требования; дороже и сложнее, но обратим. **Принято.**
- **Option D — Ждать заключения юриста.** Несовместимо с 15 октября. Отклонено.

## Decision

**Принята Option C — гибридная data residency модель.**

### Размещение по категориям

| Категория            | Нигерия                                    | Кения                          | ЮАР              | Non-PII               |
|----------------------|--------------------------------------------|--------------------------------|------------------|-----------------------|
| **PII покупателя**   | Локальный Tier III (Лагос)                 | Serving copy в Кении + primary | AWS af-south-1   | af-south-1            |
| **Payment-adjacent** | Локальный Tier III (Лагос)                 | Serving copy + primary         | af-south-1       | af-south-1 (агрегаты) |
| **PII продавца**     | Локальный Tier III                         | Serving copy                   | af-south-1       | af-south-1            |
| **Заказы**           | Локальный Tier III + агрегаты в af-south-1 | Serving copy + агрегаты        | af-south-1       | af-south-1            |
| **Логи / метрики**   | af-south-1 (masked)                        | af-south-1 (masked)            | af-south-1       | af-south-1            |
| **Каталог / CDN**    | af-south-1 + CDN                           | af-south-1 + CDN               | af-south-1 + CDN | af-south-1            |

### Маскирование

- PII в логах, метриках, трейсах — **masked** (hash / token / redaction).
- Платёжные реквизиты — **tokenized** через партнёра; мы храним только ref/last4.
- Псевдонимизированные order data — считаем PII до заключения; маскируем в non-PII контекстах.

### Шифрование и управление ключами

- **At rest:** AES-256; **CMEK** для PII (AWS KMS / GCP Cloud KMS / локальный KMS).
- **In transit:** TLS 1.2+; mTLS между сервисами.
- **Ключи:** контролируются компанией; ротация; аудит доступа.
- **Нигерийские PII:** ключи — в локальном KMS (in-country), не во Франкфурте.

### Репликация

- **Нигерийские PII:** primary — локальный Tier III; репликация — **только in-country** (второй сайт/провайдер) до legal
  clearance. Трансграничная репликация — запрещена.
- **Кенийские PII:** serving copy в Кении; синхронизация с af-south-1 для non-PII логики; PII — только в Кении и
  af-south-1 (если s72 gateway позволяет).
- **SA PII:** primary — af-south-1; репликация — в пределах af-south-1 (multi-AZ).
- **Non-PII:** af-south-1 multi-AZ; fallback — Франкфурт/Париж только после legal clearance.

### Сроки хранения

- **Payment-adjacent:** 7 лет (предположение по Kenya guidance; уточняется)[reference:76].
- **Order records:** 5 лет (коммерческая необходимость; уточняется).
- **Traffic/subscriber-like data:** до 2 лет (Нигерия, Cybercrimes Act)[reference:77].
- **Логи:** 30 дней (MVP); 90 дней — post-MVP.
- **Audit log:** immutable; retention по требованию регулятора.
- **Маркетинговые consent records:** срок действия consent + 2 года.

### Обратимость (ключевой раздел)

Решение **обратимо** по следующим причинам:

1. **Data classification:** каждая категория данных имеет явный residency-тег; при изменении требований меняется тег и
   политика, а не код.
2. **Storage abstraction:** доступ к данным — через repository/DAO слой; смена backend (локальный → hyperscaler или
   наоборот) — конфигурация + миграция, не переписывание ядра.
3. **Policy-as-code:** geo-restrictions и residency enforcement — декларативные политики (AWS Organizations SCP / GCP
   Assured Workloads / Azure Policy); изменение политики не требует релиза.
4. **Anti-corruption layer для партнёров:** платежи и логистика изолированы; смена партнёра не влияет на residency.
5. **Контейнеризация:** сервисы portable; перенос между провайдерами/регионами — через стандартные образы и IaC.
6. **Контракты:** с локальным провайдером — без multi-year commitment; месячный rolling contract или минимальный срок,
   чтобы можно было уйти после заключения.
7. **Триггеры пересмотра:** заключение юриста (4–6 недель); NDPC/ODPC/Information Regulator guidance; рост GMV > $
   50M/год; 500k пользователей.

**Что может потребовать переписывания:** если юрист скажет, что нигерийские PII **не** требуют in-country hosting
(маловероятно), — можно консолидировать в af-south-1; это миграция данных + смена политики, не переписывание. Если юрист
скажет, что кенийские payment data требуют **полной** локализации (не serving copy), — добавить локальный кенийский
узел; это расширение, не переписывание. Если юрист скажет, что POPIA s72 требует **consent** для всех transborder —
добавить consent gate; это конфигурация.

## Consequences

### Positive

- **Проходит известные требования** на 15 октября: NDPR/NDPA, Kenya DPA serving copy, POPIA.
- **Обратимость:** data classification + storage abstraction + policy-as-code + контейнеры.
- **Соответствие инвестору:** «данные в стране» для NG PII.
- **Соответствие CFO:** локальный Tier III может быть дешевле hyperscaler для in-country PII; нет multi-year commitment.
- **Anti-corruption layer** сохраняет возможность смены партнёров и провайдеров.

### Negative

- **Сложность:** три среды (локальный NG, af-south-1, Kenya serving copy); больше операционной нагрузки на 6
  контракторов.
- **Стоимость:** гибрид дороже single hyperscaler; локальный Tier III может иметь менее зрелые managed services.
- **SLA:** локальный провайдер — договорной SLA, ниже, чем у hyperscaler.
- **Latency:** кросс-региональные вызовы (NG ↔ af-south-1) добавляют 60–150 ms; нужно кеширование и асинхронность.
- **Зависимость от локального провайдера:** если провайдер не соответствует NDPR, нужно быстро переключиться;
  митигация — второй локальный провайдер / colocation.

### Neutral / Follow-up

- **Пересмотр через 4–6 недель:** после заключения юриста — уточнить категории, retention, transfer gateways; обновить
  `data-residency-map.md` и политики.
- **Триггеры:** NDPC/ODPC/Information Regulator guidance; рост GMV; 500k пользователей → пересмотр ADR.
- **Связанные ADR:** ADR-001 (архитектурный стиль), ADR-002 (кеширование).

## References

- Task1 [`contradictions.md`](./../Task1/contradictions.md) C-07, C-08
- Task2 [`adr-001-architecture-style.md`](./../Task2/adr-001-architecture-style.md)
- [`regulatory-analysis.md`](./regulatory-analysis.md)
- [`data-residency-map.md`](./data-residency-map.md)
- [`cloud-regions-comparison.md`](./cloud-regions-comparison.md)
- Артефакт 3 (legal letter), Артефакт 7 (investor note)
- Публичные источники: Chambers TMT 2026[reference:78]; POPIA s69/s72[reference:79]; ODPC
  guidance[reference:80][reference:81]; Nigeria local data centres[reference:82][reference:83]