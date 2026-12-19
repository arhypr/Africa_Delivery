# Data Residency Map — Africa Delivery

> Task 4. Категория данных → страна субъекта → где хранится → где обрабатывается → правовое основание → техническая
> мера.
> Источники: `regulatory-analysis.md`, Артефакт 3, `Data_Residency_Map_RU.md`, `adr-003-data-residency.md`.

## Assumptions

- **Консервативное допущение** действует до заключения юриста (4–6 недель): нигерийские PII — в Нигерии; кенийские PII —
  serving copy в Кении; SA PII — в ЮАР.
- **Франкфурт/Париж** — только fallback для non-PII (метаданные, агрегаты, статика) и только после legal clearance.
- **Псевдонимизированные данные заказов** — вопрос к юристу; до ответа считаем их PII, если они позволяют повторную
  идентификацию.
- **Локальный нигерийский провайдер** — Tier III data centre (Kasi Cloud / MTN / Rack Centre),
  NDPR-compliant[reference:38][reference:39].
- **AWS af-south-1** — primary compute для non-PII и SA PII; **GCP/Azure Johannesburg** — fallback-рассмотрение.
- **Retention** — по Артефакту 3 и публичным guidance; точные сроки — предмет заключения.

## Data Residency Map

| Категория данных                                         | Страна субъекта | Где хранится                                                                  | Где обрабатывается                                               | Правовое основание                                         | Техническая мера                                                                |
|----------------------------------------------------------|-----------------|-------------------------------------------------------------------------------|------------------------------------------------------------------|------------------------------------------------------------|---------------------------------------------------------------------------------|
| **Имя, телефон, email покупателя**                       | Нигерия         | Локальный Tier III (Лагос)                                                    | Локальный узел + primary compute (af-south-1) для non-PII логики | NDPA; NCC/NITDA; консервативно — in-country                | Шифрование at rest (AES-256, CMEK); TLS; geo-restrictions; маскирование в логах |
| **Имя, телефон, email покупателя**                       | Кения           | Serving copy в Кении (локальный/региональный узел с синхронизацией) + primary | Региональный узел; af-south-1 для non-PII                        | DPA 2019 (strategic interest — serving copy)               | Serving copy; синхронизация; CMEK; TLS                                          |
| **Имя, телефон, email покупателя**                       | ЮАР             | AWS af-south-1 (Кейптаун) / Azure SA North / GCP africa-south1                | af-south-1                                                       | POPIA s72 gateway (уточняется)                             | Шифрование; TLS; consent record                                                 |
| **Payment-adjacent: сумма, статус, provider ref, last4** | Нигерия         | Локальный Tier III (Лагос)                                                    | Локальный узел; партнёрский API                                  | NDPA + NCP2025 (financial data — in-country)[reference:40] | CMEK; tokenization; маскирование; аудит                                         |
| **Payment-adjacent**                                     | Кения           | Serving copy в Кении + primary                                                | Региональный узел; партнёрский API                               | DPA 2019; payment data strict                              | CMEK; tokenization; retention 7 лет (предположение)                             |
| **Payment-adjacent**                                     | ЮАР             | af-south-1                                                                    | af-south-1                                                       | POPIA s72                                                  | CMEK; tokenization                                                              |
| **Идентификаторы продавца (KYC, бизнес-данные)**         | Нигерия         | Локальный Tier III                                                            | Локальный узел                                                   | NDPA; NCC/NITDA                                            | CMEK; доступ по ролям                                                           |
| **Идентификаторы продавца**                              | Кения           | Serving copy в Кении                                                          | Региональный узел                                                | DPA 2019                                                   | CMEK                                                                            |
| **Идентификаторы продавца**                              | ЮАР             | af-south-1                                                                    | af-south-1                                                       | POPIA                                                      | CMEK                                                                            |
| **Заказы (order records, статусы)**                      | Нигерия         | Локальный Tier III + агрегаты в af-south-1                                    | Локальный узел; агрегаты — af-south-1                            | NDPA; псевдонимизация                                      | Псевдонимизация; CMEK; маскирование                                             |
| **Заказы**                                               | Кения           | Serving copy + агрегаты в af-south-1                                          | Региональный узел; агрегаты — af-south-1                         | DPA 2019                                                   | Псевдонимизация; CMEK                                                           |
| **Заказы**                                               | ЮАР             | af-south-1                                                                    | af-south-1                                                       | POPIA                                                      | Псевдонимизация; CMEK                                                           |
| **Каталог (товары, изображения, цены)**                  | Все             | CDN + af-south-1; изображения — object storage                                | CDN + af-south-1                                                 | Non-PII                                                    | CDN TTL; versioned URLs                                                         |
| **Логи (application, audit)**                            | Все             | Loki в af-south-1 (masked PII); audit — immutable bucket в Кейптауне          | af-south-1                                                       | Non-PII после маскирования; audit — regulatory             | Маскирование PII; retention 30/90 дней; immutable                               |
| **Метрики, трейсы**                                      | Все             | Prometheus/Tempo в af-south-1                                                 | af-south-1                                                       | Non-PII                                                    | Sampling; no PII in labels                                                      |
| **Аналитика (агрегаты)**                                 | Все             | af-south-1                                                                    | af-south-1                                                       | Non-PII / агрегаты                                         | Агрегация; k-anonymity                                                          |
| **Маркетинговые контакты (opt-in)**                      | Все             | Per-country; SA — только opt-in                                               | af-south-1 (non-PII)                                             | POPIA s69; NDPA; DPA                                       | Consent record; opt-out; **купленная база 410k не используется**                |
| **SMS-база 410k (приобретённая)**                        | Нигерия / ЮАР   | **Не загружается / не используется** до legal clearance                       | —                                                                | POPIA s69 — запрещено без opt-in[reference:41]             | Изолирована; не подключена к отправке; legal hold                               |

## Правила трансграничной передачи

| Сценарий                                                      | Условие                                                                                            | Действие                                               |
|---------------------------------------------------------------|----------------------------------------------------------------------------------------------------|--------------------------------------------------------|
| Нигерийские PII → af-south-1                                  | **Запрещено** до legal clearance; после — только при adequate protection / SCC / BCR[reference:42] | Хранить в Нигерии; fallback — только non-PII           |
| Кенийские PII → af-south-1                                    | Разрешено при serving copy в Кении + safeguards                                                    | Синхронизация serving copy; CMEK                       |
| SA PII → af-south-1                                           | Разрешено при s72 gateway (adequate protection / BCR / consent)[reference:43]                      | Хранить в af-south-1; consent record                   |
| Non-PII (агрегаты, логи после маскирования) → Франкфурт/Париж | Разрешено как fallback                                                                             | Только после legal clearance; CMEK                     |
| Любая передача при отсутствии условия                         | **Запрещено**                                                                                      | Блокировка на уровне policy-as-code + geo-restrictions |

## Технические меры (сводка)

- **Шифрование at rest:** AES-256; CMEK для PII; ключи — в KMS, контролируются компанией.
- **Шифрование in transit:** TLS 1.2+; mTLS между сервисами.
- **Маскирование:** PII в логах, метриках, трейсах; только masked/токенизированные значения.
- **Geo-restrictions:** policy-as-code (AWS Organizations / GCP Assured Workloads / Azure Policy) — запрет создания
  ресурсов с PII вне разрешённых регионов.
- **Tokenization:** платёжные реквизиты — через партнёра; мы храним только token/ref.
- **Audit:** immutable audit log в Кейптауне; доступ только read-only.
- **Consent:** consent record per user; opt-in/opt-out; проверка перед маркетингом.
- **Retention:** per-category; автоматическая очистка; legal hold для споров.