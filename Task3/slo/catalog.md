# SLO Contract — Catalog

> Task 3. Структура по модели OpenSLO: SLI, SLO, SLA.
> Сервис: Catalog (каталог, поиск, карточки товаров). Владелец: Product/Engineering.

## Service

- **Name:** catalog
- **Description:** каталог товаров, поиск, карточки, категории.
- **Owner:** Engineering (Catalog team)
- **Consumers:** Buyer app, Seller web, Admin, Search.

## SLI

| SLI              | Описание                                          | Источник                                             | Формула                                                                                                             |
|------------------|---------------------------------------------------|------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| **Availability** | Доля успешных запросов к Catalog API              | Prometheus `http_requests_total`                     | `sum(rate(http_requests_total{job="catalog",code!~"5.."}[5m])) / sum(rate(http_requests_total{job="catalog"}[5m]))` |
| **Latency p99**  | p99 latency Catalog API                           | Prometheus histogram `http_request_duration_seconds` | `histogram_quantile(0.99, sum(rate(http_request_duration_seconds_bucket{job="catalog"}[5m])) by (le))`              |
| **Freshness**    | Доля товаров, обновлённых < 5 мин после изменения | Event log                                            | `updated_within_5m / total_updated`                                                                                 |

## SLO

| SLO          | Target       | Window  | Error budget           | Burn rate alert     |
|--------------|--------------|---------|------------------------|---------------------|
| Availability | **99,9%**    | 30 дней | 43,2 мин/мес           | 14,4x за 1 ч → page |
| Latency p99  | **< 500 ms** | 30 дней | 0,1% запросов > 500 ms | 14,4x за 1 ч → page |
| Freshness    | **99%**      | 30 дней | 1% товаров > 5 мин     | 10x за 1 ч → ticket |

## SLA

- **Гарантия бизнесу:** Catalog доступен 99,9% в месяц; p99 < 500 ms.
- **При нарушении:**
    - Превышение error budget → incident, postmortem, release freeze до устранения.
    - Деградация p99 > 2x SLO → incident, эскалация к on-call.
    - Freshness > 5 мин → уведомление seller support; ручная проверка.
- **Компенсация:** внутренний SLA; для партнёров — по договору.

## Measurement & alerting

- **Prometheus:** `catalog_availability`, `catalog_latency_p99`.
- **Grafana:** dashboard `Catalog SLO`.
- **Alerts:** burn rate > 14,4x (1 ч) → page; > 6x (6 ч) → ticket.
- **Review:** еженедельно; error budget policy — ежемесячно.