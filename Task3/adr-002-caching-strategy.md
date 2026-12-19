# ADR-002: Caching Strategy

- **Status:** Accepted
- **Date:** 2026-08-19
- **Deciders:** Solution Architect (author), CTO (consulted), CFO (budget), CEO (product)
- **Related:**
    - Task1 [`contradictions.md`](./../Task1/contradictions.md): **C-05** (managed vs self-hosted), **C-10**
      (маркетинговое обещание «< 2 сек до первого товара» vs MVP scope)
    - Task2 [`adr-001-architecture-style.md`](./../Task2/adr-001-architecture-style.md)
    - [`nfr-registry.md`](./nfr-registry.md): **NFR-04**, **NFR-05**, **NFR-34**
    - [`fmea.md`](./fmea.md): **F-02** (Redis / кеш), **F-14** (инвалидация)
    - [`observability.md`](./observability.md)
    - Артефакт 2 (2 сек до первого товара), Артефакт 6 ($5k/мес)

## Context

Africa Delivery — mobile-first маркетплейс с трафиком 3G/4G, нестабильным покрытием и требованием «меньше 2 секунд до
первого товара» (Артефакт 2). Каталог read-heavy; изображения товаров тяжёлые; поиск и карточки товаров должны быть
быстрыми. При этом бюджет облака $5 000/мес (Артефакт 6), команда 6 контракторов, MVP за 8 недель. Нужна стратегия
кеширования, которая:

- снижает latency и нагрузку на БД;
- не ломает консистентность (цены, наличие);
- укладывается в бюджет;
- имеет явные TTL и механизм инвалидации (не «Redis как универсальный кеш»).

## Decision drivers

- Latency p95 < 2 s до первого товара на 3G; API p99 < 500 ms.
- Стоимость: CDN + Redis + in-process в пределах $5k/мес.
- Консистентность: цены и наличие не должны быть устаревшими дольше допустимого.
- Простота: 6 контракторов, 8 недель.
- Наблюдаемость: hit ratio, invalidation lag.
- Отказоустойчивость: кеш не должен быть single point of failure.

## Options considered

- **Option A — No cache.** Просто, но latency и нагрузка на БД не выдерживают 3G и пики. Отклонено.
- **Option B — Redis как универсальный кеш.** Быстро, но без TTL/инвалидации приводит к устаревшим данным и росту
  расходов. Отклонено как единственный подход.
- **Option C — Многоуровневое кеширование: CDN → Redis → in-process.** Принято.
- **Option D — Только CDN.** Не покрывает API и динамические данные. Отклонено.

## Decision

**Принята Option C — многоуровневое кеширование.**

### Уровни

1. **CDN (edge):** изображения товаров, статика, JS/CSS. TTL 30 дней; immutable URLs с версией
   (`/img/{product_id}/{version}.webp`). Инвалидация — смена версии при обновлении изображения.
2. **Redis (shared):** карточки товаров, результаты поиска, сессии, конфигурация, rate limiting. TTL по типу данных;
   инвалидация по событию + TTL fallback.
3. **In-process (local):** справочники, категории, фича-флаги. TTL 5 мин; инвалидация по событию.

### TTL и инвалидация

| Данные                    | Уровень    | TTL     | Инвалидация                               | Комментарий                                |
|---------------------------|------------|---------|-------------------------------------------|--------------------------------------------|
| Изображения товаров       | CDN        | 30 дней | Смена версии URL                          | Immutable; версия при обновлении           |
| Статика (JS/CSS)          | CDN        | 7 дней  | Смена версии                              | Хеш в имени файла                          |
| Карточка товара           | Redis      | 5 мин   | Событие `product.updated` → invalidate    | TTL fallback                               |
| Результаты поиска         | Redis      | 60 с    | TTL                                       | Допустима краткая устарелость              |
| Категории/справочники     | In-process | 5 мин   | Событие `category.updated`                | Низкая частота изменений                   |
| Сессии                    | Redis      | 30 мин  | Logout / expiry                           | Безопасность                               |
| Конфигурация / фича-флаги | In-process | 1 мин   | Событие `config.updated`                  | Быстрая реакция                            |
| Rate limiting             | Redis      | 1 мин   | TTL                                       | Скользящее окно                            |
| Цены / наличие            | Redis      | 30 с    | Событие `price.updated` / `stock.updated` | Короткий TTL; критично для консистентности |

### Инвалидация

- **Event-driven:** при обновлении товара/цены/наличия публикуется событие; consumer инвалидирует ключи Redis и
  in-process.
- **TTL fallback:** если событие не доставлено, TTL ограничивает устарелость.
- **Versioned keys:** для CDN и критичных данных — версия в ключе.
- **Cache-aside:** приложение читает из кеша; при промахе — из БД и заполняет кеш.
- **Мониторинг:** hit ratio, invalidation lag, stale reads.

### Отказоустойчивость

- Redis — не single point of failure: при недоступности — fallback на БД; circuit breaker.
- CDN — fallback на origin.
- In-process — fallback на Redis/БД.

## Consequences

### Positive

- Latency p95 < 2 s достигается за счёт CDN + Redis.
- Нагрузка на БД снижается; бюджет $5k/мес выдерживается.
- Явные TTL и инвалидация предотвращают устаревшие цены/наличие.
- Наблюдаемость: hit ratio, invalidation lag.

### Negative

- Сложность: три уровня, event-driven инвалидация.
- Риск устаревших данных при сбое событий — митигация TTL.
- Redis требует мониторинга и backup (сессии).
- CDN-инвалидация по версии требует дисциплины.

### Neutral / Follow-up

- Пересмотр TTL при росте нагрузки.
- Multi-CDN — post-MVP.
- Кеш поиска — пересмотреть при росте каталога > 100k SKU.

## References

- Task2 [`adr-001-architecture-style.md`](./../Task2/adr-001-architecture-style.md)
- [`nfr-registry.md`](./nfr-registry.md)
- [`fmea.md`](./fmea.md)
- [`observability.md`](./observability.md)
- Артефакт 2 (2 сек до первого товара), Артефакт 6 ($5k/мес)