# NFR Registry — Africa Delivery

> Task 3. Реестр нефункциональных требований, включая критерии Cloud Native (CNCF).
> Источники: Артефакт 1, 2, 5, 6; Task1 `contradictions.md`; Task2 `adr-001-architecture-style.md`;
> `availability-economics.md`.

## Assumptions

- **$5 000/мес** — жёсткий потолок облака (Артефакт 6).
- **6 контракторов**, headcount frozen (Артефакт 6).
- **MVP:** Нигерия и Кения, 5 000 SKU, 100 продавцов, M-Pesa/Flutterwave, SMS/мессенджеры, простой ЛК покупателя,
  базовая аналитика.
- **SLO по сервисам**, не единый на систему (см. `availability-economics.md`).
- **CNCF criteria** трактуются как требования к платформе: контейнеризация, оркестрация, API-first, наблюдаемость,
  GitOps, отказоустойчивость, portability.
- Ссылки на артефакты — по нумерации входных материалов.

## Реестр

| ID         | Категория       | Требование                         | Метрика               | Целевое значение                                    | Способ проверки                           | Источник                                |
|------------|-----------------|------------------------------------|-----------------------|-----------------------------------------------------|-------------------------------------------|-----------------------------------------|
| **NFR-01** | Availability    | Catalog доступен                   | Uptime / success rate | 99,9% (30 дней)                                     | Prometheus SLI; synthetic checks          | Артефакт 1; `availability-economics.md` |
| **NFR-02** | Availability    | Payments доступны                  | Uptime / success rate | 99,95% (30 дней)                                    | Prometheus SLI; партнёрские health checks | Артефакт 1; `availability-economics.md` |
| **NFR-03** | Availability    | Notifications доступны             | Uptime / success rate | 99,9% (30 дней)                                     | Prometheus SLI; очередь                   | Артефакт 1; `availability-economics.md` |
| **NFR-04** | Performance     | Поиск/каталог API p99              | Latency p99           | < 500 ms                                            | Prometheus histogram; нагрузочный тест    | Артефакт 2 (2 сек до первого товара)    |
| **NFR-05** | Performance     | End-to-end до первого товара на 3G | Latency p95           | < 2 s                                               | Synthetic mobile test; RUM                | Артефакт 2                              |
| **NFR-06** | Performance     | Payment API p99                    | Latency p99           | < 5 s (включая партнёра)                            | Prometheus; партнёрские логи              | Артефакт 2; Артефакт 5                  |
| **NFR-07** | Performance     | Notification delivery p95          | Latency p95           | SMS < 60 s; push < 5 min                            | Очередь; провайдерские отчёты             | Артефакт 2                              |
| **NFR-08** | Scalability     | Горизонтальное масштабирование     | RPS / поды            | Linear до 10x MVP; 10M пользователей — target       | Нагрузочный тест; HPA                     | Артефакт 5                              |
| **NFR-09** | Scalability     | Очередь выдерживает пик            | Queue depth / lag     | < 5 мин lag при x10 пике                            | Метрики очереди                           | Артефакт 5                              |
| **NFR-10** | Reliability     | RTO для Catalog                    | Recovery time         | < 15 мин (MVP)                                      | DR-учения                                 | Артефакт 5; `availability-economics.md` |
| **NFR-11** | Reliability     | RPO для Payments                   | Recovery point        | < 5 мин (MVP); 0 — target post-MVP                  | Backup/restore тест                       | Артефакт 5                              |
| **NFR-12** | Reliability     | Retry с backoff для партнёров      | Retry policy          | 3 попытки, exponential backoff + jitter             | Конфиг; тест                              | `fmea.md`                               |
| **NFR-13** | Reliability     | Circuit breaker для партнёров      | Failure threshold     | 50% ошибок за 30 с → open 60 с                      | Конфиг; chaos test                        | `fmea.md`                               |
| **NFR-14** | Security        | Шифрование in transit              | TLS                   | TLS 1.2+; mTLS между сервисами                      | Скан; конфиг                              | Артефакт 3                              |
| **NFR-15** | Security        | Шифрование at rest                 | Encryption            | AES-256; CMEK для PII                               | Аудит; KMS                                | Артефакт 3; `Data_Residency_Map_RU.md`  |
| **NFR-16** | Security        | Secrets management                 | No secrets in code    | 100% secrets в vault                                | Скан репозитория                          | Артефакт 3                              |
| **NFR-17** | Compliance      | NDPR: нигерийские PII в стране     | Data residency        | 100% PII в Nigeria                                  | Аудит; geo-restrictions                   | Артефакт 3; Артефакт 7                  |
| **NFR-18** | Compliance      | POPIA: consent management          | Consent record        | 100% маркетинговых коммуникаций с consent           | Аудит; consent log                        | Артефакт 3                              |
| **NFR-19** | Compliance      | KICA/DPA: breach notification      | Notification time     | 48 ч processor → controller; 72 ч controller → ODPC | Incident runbook                          | Артефакт 3                              |
| **NFR-20** | Observability   | Четыре золотых сигнала             | Coverage              | 100% сервисов: latency, traffic, errors, saturation | Аудит dashboard                           | `observability.md`                      |
| **NFR-21** | Observability   | Distributed tracing                | Trace coverage        | 100% request path; OTel                             | Jaeger/Tempo                              | Артефакт 5                              |
| **NFR-22** | Observability   | Centralized logs                   | Log coverage          | 100% сервисов; structured JSON                      | Loki                                      | Артефакт 5                              |
| **NFR-23** | Cloud Native    | Containerization                   | Containers            | 100% сервисов в контейнерах                         | CI/CD                                     | Артефакт 5                              |
| **NFR-24** | Cloud Native    | Orchestration                      | Kubernetes            | Managed K8s / container runtime                     | Манифесты                                 | Артефакт 5                              |
| **NFR-25** | Cloud Native    | API-first                          | OpenAPI               | 100% внешних API с OpenAPI                          | Реестр API                                | Артефакт 5                              |
| **NFR-26** | Cloud Native    | GitOps                             | Declarative           | 100% деплойментов через ArgoCD                      | Аудит                                     | Артефакт 5                              |
| **NFR-27** | Cloud Native    | Portability                        | No lock-in            | Контейнеры + стандартные API; on-prem опция         | Архитектурный обзор                       | Артефакт 5; Артефакт 6                  |
| **NFR-28** | Cost            | Облако в пределах бюджета          | $/мес                 | ≤ $5 000/мес (год 1)                                | TCO; billing                              | Артефакт 6                              |
| **NFR-29** | Cost            | Стоимость заказа                   | $/order               | ≤ $0,50 (год 2)                                     | TCO                                       | Task2 `tco-model-summary.md`            |
| **NFR-30** | Usability       | Работа на 3G/4G                    | Page weight           | < 200 KB first view; WebP                           | Lighthouse; RUM                           | Артефакт 2                              |
| **NFR-31** | Usability       | USSD/SMS fallback                  | Coverage              | 100% ключевых сценариев заказа                      | Тест                                      | `Materials-for-the-project-work.txt`                              |
| **NFR-32** | Maintainability | Модульные границы                  | Module coupling       | Модули с явными API; без циклических зависимостей   | Архитектурный линтер                      | Task2 ADR-001                           |
| **NFR-33** | Data            | Backup                             | Backup frequency      | Ежедневно; retention 30 дней                        | Backup-тест                               | Артефакт 3                              |
| **NFR-34** | Data            | Cache TTL                          | TTL                   | По типу данных; см. ADR-002                         | Конфиг; аудит                             | `adr-002-caching-strategy.md`           |
| **NFR-35** | Operations      | Runbooks                           | Coverage              | 100% критических сервисов                           | Аудит                                     | `observability.md`                      |

## Cloud Native criteria (CNCF) — сводка

| Критерий                | NFR       | Статус на MVP                                   |
|-------------------------|-----------|-------------------------------------------------|
| Containerization        | NFR-23    | Да                                              |
| Orchestration           | NFR-24    | Да (managed K8s / container runtime)            |
| API-first               | NFR-25    | Да                                              |
| Observability           | NFR-20–22 | Да                                              |
| GitOps                  | NFR-26    | Да (ArgoCD)                                     |
| Resilience              | NFR-10–13 | Частично: warm standby, circuit breaker, retry  |
| Portability             | NFR-27    | Да: контейнеры + стандартные API; on-prem опция |
| Automation              | NFR-26    | Да: CI/CD + IaC                                 |
| Security                | NFR-14–16 | Да: TLS, mTLS, secrets vault                    |
| Full CNCF certification | —         | Post-MVP                                        |

## Как проверять

- **SLI/SLO** — Prometheus + Grafana; synthetic checks.
- **Latency** — histogram + RUM.
- **Security** — сканирование, аудит, пентест.
- **Compliance** — аудит data residency, consent log, incident runbook.
- **Cost** — billing + TCO.
- **Cloud Native** — архитектурный обзор, CI/CD, ArgoCD.