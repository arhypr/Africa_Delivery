# Regulatory Analysis — Nigeria, Kenya, South Africa

> Task 4. Разбор по трём странам: что известно точно, что предположение.
> Источники: Артефакт 3 (legal letter), `Materials-for-the-project-work.txt`, `Data_Residency_Map_RU.md`, публичные
> источники (Chambers TMT 2026,
> ODPC guidance, POPIA s69/s72).

## Assumptions

- **Юридическое письмо предварительное**; конкретика (retention, transfer mechanisms, scope of personal data,
  pseudonymised data) — через 4–6 недель (Артефакт 3).
- **Мы не являемся телеком-оператором**, но обрабатываем subscriber/consumer-подобные данные (телефон, заказы, платежи).
  Нигерийские NCC/NITDA guidelines применяются к телеком-сектору; для маркетплейса применяем **консервативное чтение**:
  считаем payment-adjacent и subscriber-подобные данные подпадающими под локальные требования.
- **National Cloud Policy 2025 (Нигерия)** требует in-country hosting для sensitive government and financial
  data[reference:6]. Наши платёжные данные считаем «financial data» до подтверждения обратного.
- **POPIA s69** — strict opt-in для electronic direct marketing non-customers; s72 — transfer gateway[reference:7].
- **Kenya DPA 2019** — «strategic interest» данные должны иметь serving copy в Кении; breach notification 48 ч
  processor → controller, 72 ч controller → ODPC[reference:8][reference:9].
- **Точный перечень категорий** и применимость к нашему профилю — предмет юридического заключения; до него действует
  консервативное допущение.

## Нигерия

| Аспект                      | Что известно точно                                                                                                                                                                                    | Что предположение                                                                               | Источник       |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------|----------------|
| **Регулятор**               | NDPC (Nigeria Data Protection Commission); NDPA 2023 + GAID (с 19.09.2025)                                                                                                                            | —                                                                                               | [reference:10] |
| **Локализация**             | NCC/NITDA guidelines требуют хостинга subscriber/consumer data в Нигерии; NDPA допускает трансграничную передачу только при adequate protection или NDPC-approved SCC/BCR[reference:11]               | Применимость к маркетплейсу (не телеком) — не подтверждена; мы применяем консервативно          | [reference:12] |
| **Финансовые данные**       | National Cloud Policy 2025 требует in-country hosting для sensitive financial data; локальные провайдеры (Kasi Cloud, MTN, Rack Centre) предлагают NDPR-compliant hosting[reference:13][reference:14] | Payment-adjacent personal data (телефон, сумма, ID) — считаем «financial data» до подтверждения | [reference:15] |
| **Трансграничная передача** | Разрешена при adequate protection / SCC / BCR; NDPC может запретить передачу отдельных категорий[reference:16]                                                                                        | Какие именно категории NDPC запретит — неизвестно                                               | [reference:17] |
| **Breach / retention**      | Cybercrimes Act: traffic/subscriber data — до 2 лет; billing records — минимум 2 года[reference:18]                                                                                                   | Применимость к маркетплейсу — предположение                                                     | [reference:19] |
| **DPO / регистрация**       | Требуется регистрация, DPO, ежегодный аудит (Артефакт 3)                                                                                                                                              | —                                                                                               | Артефакт 3     |

**Консервативное допущение для Нигерии:** нигерийские PII (включая payment-adjacent) хранятся **в Нигерии** у локального
Tier III провайдера; трансграничная передача — только после legal clearance; Франкфурт — не для нигерийских PII.

## Кения

| Аспект                    | Что известно точно                                                                                                                                                                                                           | Что предположение                                                                                             | Источник                   |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|----------------------------|
| **Регулятор**             | ODPC (Office of the Data Protection Commissioner); DPA 2019 + KICA                                                                                                                                                           | —                                                                                                             | Артефакт 3; [reference:20] |
| **Локализация**           | Данные «strategic interest» (назначаются Cabinet Secretary ICT) должны иметь **serving copy** в Кении; processing — через сервер/data centre в Кении или хранение как минимум одной serving copy[reference:21][reference:22] | Какие именно категории нашего профиля попадут в «strategic interest» — неизвестно; payment data, вероятно, да | [reference:23]             |
| **Payment-adjacent data** | Требования строже, чем к общим клиентским данным (Артефакт 3); ODPC guidance по transport sector: payment details — retention 7 лет[reference:24]                                                                            | Применимость 7-летнего retention к маркетплейсу — предположение                                               | [reference:25]             |
| **Breach notification**   | Processor → controller: 48 ч; controller → ODPC: 72 ч; уведомление субъектов — без неоправданной задержки[reference:26]                                                                                                      | —                                                                                                             | [reference:27]             |
| **Cross-border**          | Разрешена при safeguards; для strategic interest — serving copy в Кении                                                                                                                                                      | —                                                                                                             | [reference:28]             |
| **Регистрация**           | Controller/processor регистрируются, продление каждые 3 года[reference:29]                                                                                                                                                   | —                                                                                                             | [reference:30]             |

**Консервативное допущение для Кении:** кенийские PII имеют **serving copy в Кении** (локальный или региональный узел с
синхронизацией); payment-adjacent — retention 7 лет до подтверждения; breach 48/72 ч.

## ЮАР

| Аспект                          | Что известно точно                                                                                                                                                                                         | Что предположение                                                     | Источник       |
|---------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------|----------------|
| **Регулятор**                   | Information Regulator (POPIA); CPA + NCC Opt-Out Registry                                                                                                                                                  | —                                                                     | [reference:31] |
| **Direct marketing**            | POPIA s69: strict opt-in для electronic direct marketing non-customers; купленная база (third-party lead-generation broker) **запрещена** без explicit prior consent (Form 4 или equivalent)[reference:32] | Купленная база 410k — не соответствует; SMS-кампания по ней незаконна | [reference:33] |
| **Existing customer exception** | s69(3): soft opt-in только если contact получен напрямую в контексте prior sale, маркетинг только своих похожих продуктов, есть opt-out[reference:34]                                                      | Применимость к нашим будущим покупателям — да; к купленной базе — нет | [reference:35] |
| **Transborder (s72)**           | Transfer допустим только при: adequate protection / BCR / binding agreement / consent / necessity / public interest[reference:36]                                                                          | Конкретный gateway для нашего набора данных — уточняется              | [reference:37] |
| **Consent management**          | Обязательно, доказуемо (Артефакт 3)                                                                                                                                                                        | —                                                                     | Артефакт 3     |
| **Локализация**                 | POPIA **не требует** strict localization как NDPR; ключевой вопрос — gateway для transborder                                                                                                               | Мы всё равно храним SA PII в ЮАР (консервативно) до заключения        | Артефакт 3     |

**Консервативное допущение для ЮАР:** SA PII хранятся **в ЮАР** (AWS af-south-1 / Azure South Africa North / GCP
africa-south1); маркетинг — только с opt-in; купленная база 410k **не используется** до legal clearance.

## Сводная матрица «точно / предположение»

| Требование                      | Нигерия                                       | Кения                                                                                 | ЮАР                                                                    |
|---------------------------------|-----------------------------------------------|---------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| Локализация PII                 | **Точно** (NCC/NITDA + NCP2025 для financial) | **Точно** для strategic interest (serving copy); **предположение** для нашего профиля | **Не требуется** strict localization; transborder gateway — уточняется |
| Payment-adjacent data           | **Точно** — in-country (NCP2025)              | **Предположение** — strict + serving copy                                             | **Предположение** — s72 gateway                                        |
| Consent management              | **Точно** (NDPA)                              | **Точно** (DPA)                                                                       | **Точно** (POPIA s69/s72)                                              |
| Direct marketing purchased list | **Предположение** — проблематично (NDPA)      | **Предположение** — проблематично                                                     | **Точно** — запрещено без opt-in                                       |
| Breach notification             | **Точно** (NDPA)                              | **Точно** — 48/72 ч                                                                   | **Точно** (POPIA s22)                                                  |
| Retention                       | **Точно** — до 2 лет (traffic/billing)        | **Предположение** — 7 лет payment                                                     | **Предположение**                                                      |