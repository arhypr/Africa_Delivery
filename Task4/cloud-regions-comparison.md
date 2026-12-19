# Cloud Regions Comparison — Africa Delivery

> Task 4. Сравнение AWS af-south-1, GCP africa-south1, Azure South Africa North и локального нигерийского провайдера.
> Источники: публичные прайс-листы и SLA (2026), `regulatory-analysis.md`, `data-residency-map.md`.

## Assumptions

- **Цены — list prices (on-demand), 2026**; фактические могут отличаться при negotiated rates.
- **Latency** — приблизительные round-trip значения из публичных замеров; зависят от сети и маршрутов.
- **SLA** — публичные SLA провайдеров; для локального провайдера — договорной SLA.
- **Нигерийский локальный провайдер** — Tier III (Kasi Cloud / MTN / Rack Centre),
  NDPR-compliant[reference:44][reference:45].
- **AWS af-south-1** — opt-in region; три AZ[reference:46].
- **GCP africa-south1** — три AZ; только один регион в Африке[reference:47].
- **Azure South Africa North** — три AZ; South Africa West — restricted (DR)[reference:48][reference:49].

## Сравнение

| Критерий                                              | AWS af-south-1 (Кейптаун)                                     | GCP africa-south1 (Йоханнесбург)                                            | Azure South Africa North (Йоханнесбург)                                     | Локальный нигерийский Tier III (Лагос)                                         |
|-------------------------------------------------------|---------------------------------------------------------------|-----------------------------------------------------------------------------|-----------------------------------------------------------------------------|--------------------------------------------------------------------------------|
| **Регион / AZ**                                       | 1 регион, 3 AZ[reference:50]                                  | 1 регион, 3 AZ[reference:51]                                                | 1 регион (North), 3 AZ; West — restricted[reference:52]                     | Tier III; 1–2 площадки; нет hyperscale-региона                                 |
| **Доступные сервисы**                                 | EC2, S3, RDS, Lambda, EKS; ограниченный Bedrock[reference:53] | Compute Engine, Cloud SQL, Cloud Run, BigQuery, GKE[reference:54]           | VMs, Azure SQL, AKS, PaaS; 99,99% SLA на key managed services[reference:55] | IaaS / colocation / private cloud; managed services ограничены                 |
| **Latency до Лагоса (Нигерия)**                       | ~60–150 ms[reference:56]                                      | ~60–120 ms[reference:57]                                                    | ~60–150 ms (оценка по аналогии)                                             | **< 5 ms** (in-country)[reference:58]                                          |
| **Latency до Найроби (Кения)**                        | ~60–150 ms[reference:59]                                      | ~60–120 ms[reference:60]                                                    | ~60–150 ms (оценка)                                                         | ~100–150 ms (через submarine cable)                                            |
| **Цена (пример: small compute + managed PostgreSQL)** | m7g.medium ~$39/мес; RDS db.t4g.medium ~$63/мес[reference:61] | Cloud SQL smallest ~$20–30/мес; sustained use discount до 30%[reference:62] | Сопоставимо с AWS/GCP; точные цены — по калькулятору                        | Colocation / private cloud — договорная; может быть дешевле для in-country PII |
| **Egress**                                            | $0.154/GB (Cape Town → internet)[reference:63]                | Стандартный egress; CDN edge в Лагосе/Найроби[reference:64]                 | Стандартный egress                                                          | Локальный трафик дешевле; международный — через партнёра                       |
| **SLA**                                               | Публичный SLA (EC2 99,99% при multi-AZ)                       | Публичный SLA (99,99% при multi-AZ)                                         | 99,99% на key managed services / VMs across AZ[reference:65]                | Договорной SLA; ниже, чем у hyperscaler                                        |
| **Соответствие NDPR (Нигерия)**                       | **Нет** — in-country требование не выполнено; только fallback | **Нет** — только Йоханнесбург                                               | **Нет** — только ЮАР                                                        | **Да** — NDPR-compliant hosting[reference:66]                                  |
| **Соответствие Kenya DPA (serving copy)**             | **Нет** — нужна serving copy в Кении                          | **Нет** — нужна serving copy                                                | **Нет** — нужна serving copy                                                | **Нет** — нужна кенийская serving copy                                         |
| **Соответствие POPIA (ЮАР)**                          | **Да** — in-country                                           | **Да** — in-country                                                         | **Да** — in-country                                                         | Нет (не в ЮАР)                                                                 |
| **Multi-AZ / DR**                                     | 3 AZ; DR через второй регион                                  | 3 AZ; DR через второй регион                                                | 3 AZ; region pair (West restricted)                                         | Ограниченно; DR через второй сайт/провайдера                                   |
| **On-prem / portability**                             | Контейнеры + стандартные API; on-prem опция                   | Контейнеры; GKE; portability                                                | Контейнеры; AKS; portability                                                | On-prem / private cloud по определению                                         |
| **Зрелость managed services**                         | Высокая                                                       | Высокая; Cloud Run / Cloud SQL удобны для MVP[reference:67]                 | Высокая; 99,99% SLA                                                         | Низкая; требуется больше ручной работы                                         |
| **Вывод**                                             | **Primary для non-PII и SA PII; DR**                          | **Fallback-рассмотрение**; удобен для MVP, но нет Нигерии                   | **Fallback-рассмотрение**; 3 AZ, 99,99% SLA                                 | **Обязателен для нигерийских PII**                                             |

## Вывод

**Primary compute:** AWS **af-south-1** — зрелый регион с 3 AZ, широким набором managed services, публичным SLA и
on-prem portability. Он покрывает SA PII и non-PII. Для нигерийских PII он **не подходит** — нужно in-country
размещение.

**Нигерийские PII:** локальный Tier III провайдер (Kasi Cloud / MTN / Rack Centre) — единственный вариант,
удовлетворяющий NDPR + NCP2025 на 15 октября[reference:68][reference:69]. Ограничения: меньше managed services,
договорной SLA, требуется больше ручной эксплуатации.

**Кенийские PII:** serving copy в Кении — через локальный/региональный узел (colocation / партнёрский data centre) с
синхронизацией с af-south-1 для non-PII логики. GCP/Azure Johannesburg — fallback-рассмотрение, но не primary: GCP —
один регион, Azure West restricted[reference:70].

**GCP** — сильный кандидат для MVP (Cloud Run, Cloud SQL, sustained use discount), но **не покрывает Нигерию** и имеет
только один африканский регион. **Azure** — 3 AZ и 99,99% SLA, но South Africa West restricted, а Kenya region (G42) —
stalled[reference:71].

**Итог:** гибридная модель — **локальный нигерийский Tier III для NG PII + AWS af-south-1 для primary compute/non-PII/SA
PII + кенийская serving copy**. Это дороже, чем один hyperscaler, но это единственная модель, которая проходит по
NDPR/DPA/POPIA на 15 октября и остаётся обратимой после заключения юриста.