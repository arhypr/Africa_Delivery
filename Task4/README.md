# Task 4 — Regulatory Constraints, Data Residency & Failover Strategy

## Состав директории

| Файл                                                                     | Назначение                                                                                                          |
|--------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| [`regulatory-analysis.md`](./regulatory-analysis.md)                     | Разбор требований по Нигерии, Кении и ЮАР: что известно точно, что предположение                                    |
| [`data-residency-map.md`](./data-residency-map.md)                       | Data Residency Map: категория, страна, хранение, обработка, основание, техническая мера                             |
| [`cloud-regions-comparison.md`](./cloud-regions-comparison.md)           | Сравнение AWS, GCP, Azure и локального нигерийского провайдера: сервисы, latency, цена, SLA, вывод                  |
| [`adr-003-data-residency.md`](./adr-003-data-residency.md)               | ADR № 3 «Стратегия размещения данных»: маскирование, шифрование, ключи, репликация, сроки хранения, **обратимость** |
| [`failover-plan.md`](./failover-plan.md)                                 | План отказоустойчивости и переключения: сценарии, кто решает, шаги, время, потери данных                            |
| [`reversibility-plan.md`](./reversibility-plan.md)                       | Что делаем сейчас vs что пересматриваем через 4–6 недель после заключения юриста; триггеры и стоимость изменения    |
| [`diagrams/c4-container.puml`](./diagrams/c4-container.puml)             | C4 Container Diagram, контейнеры сгруппированы по регионам                                                          |
| [`diagrams/c4-container.png`](./diagrams/c4-container.png)               | C4 Container, рендер                                                                                                |
| [`diagrams/deployment-diagram.puml`](./diagrams/deployment-diagram.puml) | Deployment Diagram: регионы, узлы, сеть, data flows                                                                 |
| [`diagrams/deployment-diagram.png`](./diagrams/deployment-diagram.png)   | Deployment Diagram, рендер                                                                                          |

## Ключевые выводы

- **Что известно точно:** Нигерия — NDPA + GAID + NCC/NITDA требуют локального хостинга subscriber/consumer data и, по
  крайней мере для финансовых данных, in-country hosting (National Cloud Policy 2025)[reference:0][reference:1]. ЮАР —
  POPIA s69: купленная база 410k **не может** использоваться без явного opt-in; s72 ограничивает трансграничную
  передачу[reference:2]. Кения — DPA 2019: данные «стратегического интереса» должны иметь **serving copy** в Кении;
  breach notification 48/72 ч[reference:3][reference:4].
- **Что остаётся предположением:** точный перечень категорий, подпадающих под нигерийскую локализацию; применимость
  кенийского требования к payment-adjacent data нашего профиля; детали POPIA s72 для нашего набора данных. Юрист даст
  это через 4–6 недель.
- **Консервативное допущение:** нигерийские PII (включая payment-adjacent) — **в Нигерии**; кенийские PII — **serving
  copy в Кении**; южноафриканские PII — **в ЮАР**, маркетинг только с opt-in. Франкфурт/Париж — **только fallback** для
  non-PII и только после legal clearance.
- **Выбор региона:** **AWS af-south-1 (Кейптаун)** как primary для compute/каталога/не-PII; **локальный нигерийский Tier
  III** (Kasi Cloud / MTN / Rack Centre) для нигерийских PII; **GCP/Azure Johannesburg** — fallback-рассмотрение, но не
  primary из-за меньшей зрелости multi-AZ и ограниченного on-prem опциона.
- **Обратимость:** данные классифицированы; storage backend абстрагирован; residency enforcement — policy-as-code +
  geo-restrictions; переключение провайдера/региона для конкретной категории — **без переписывания ядра**, через
  миграцию данных и смену конфигурации.
- **Главный конфликт:** маркетинговый план SMS по купленной базе 410k противоречит POPIA s69 и, вероятно, NDPA. До legal
  clearance SMS-база **не используется**; строим opt-in с первого дня[reference:5].

## Как читать

1. [`regulatory-analysis.md`](./regulatory-analysis.md) — что известно и что нет по трём странам.
2. [`data-residency-map.md`](./data-residency-map.md) — где какие данные лежат и на каком основании.
3. [`cloud-regions-comparison.md`](./cloud-regions-comparison.md) — почему выбран именно этот регион/провайдер.
4. [`adr-003-data-residency.md`](./adr-003-data-residency.md) — решение и его обратимость.
5. [`failover-plan.md`](./failover-plan.md) — что делаем при отказе региона/дата-центра.
6. [`reversibility-plan.md`](./reversibility-plan.md) — что пересматриваем через 4–6 недель.
