# Task 2 — Architecture Vision & Style Selection

## Состав директории

| Файл                                                               | Назначение                                                                           |
|--------------------------------------------------------------------|--------------------------------------------------------------------------------------|
| [`options-comparison.md`](./options-comparison.md)                 | Сравнение трёх архитектурных вариантов по единым критериям + итоговый вывод          |
| [`adr-001-architecture-style.md`](./adr-001-architecture-style.md) | ADR № 1 «Выбор архитектурного стиля»: решение, отвергнутые альтернативы, последствия |
| [`architecture-vision.md`](./architecture-vision.md)               | Architecture Vision: цели, принципы, target state, ключевые решения, риски, roadmap  |
| [`tco-model-summary.md`](./tco-model-summary.md)                   | Сводка ключевых цифр из `tco-model.xlsx` (review aid; canonical — xlsx)              |
| [`tco-model.xlsx`](./tco-model.xlsx)                               | TCO-модель, по листу на вариант (canonical)                                          |
| [`nairobi-script.md`](./nairobi-script.md)                         | Транскрипт выступления на 10 минут (1200–1500 слов)                                  |
| [`nairobi-slide.md`](./nairobi-slide.md)                           | Текстовое содержимое слайда (review aid; canonical — pptx)                           |
| [`nairobi-slide.pptx`](./nairobi-slide.pptx)                       | Слайд для встречи в Найроби (canonical)                                              |
| [`diagrams/c4-context.puml`](./diagrams/c4-context.puml)           | C4 Context Diagram, исходник (PlantUML + C4-PlantUML)                                |
| [`diagrams/c4-context.png`](./diagrams/c4-context.png)             | C4 Context Diagram, рендер                                                           |
| [`diagrams/use-cases.puml`](./diagrams/use-cases.puml)             | Use Case Diagram по ключевым сценариям MVP, исходник                                 |
| [`diagrams/use-cases.png`](./diagrams/use-cases.png)               | Use Case Diagram, рендер                                                             |

## Как читать

1. [`options-comparison.md`](./options-comparison.md) — три варианта, цифры, вывод.
2. [`tco-model-summary.md`](./tco-model-summary.md) — ключевые цифры TCO; полная модель — в [
   `tco-model.xlsx`](./tco-model.xlsx).
3. [`adr-001-architecture-style.md`](./adr-001-architecture-style.md) — зафиксированное решение и что откладывается.
4. [`architecture-vision.md`](./architecture-vision.md) — сквозное видение, принципы, target state, roadmap.
5. [`nairobi-script.md`](./nairobi-script.md) и [`nairobi-slide.md`](./nairobi-slide.md) — что говорить на встрече; сам
   слайд — [`nairobi-slide.pptx`](./nairobi-slide.pptx).
6. Диаграммы — [`diagrams/c4-context.puml`](./diagrams/c4-context.puml) / [
   `diagrams/c4-context.png`](./diagrams/c4-context.png) и [`diagrams/use-cases.puml`](./diagrams/use-cases.puml) / [
   `diagrams/use-cases.png`](./diagrams/use-cases.png).

## Ключевые выводы

- **Выбран Option A — Modular Monolith**, Go, PostgreSQL, managed services в пределах $5k/мес, один регион + DR standby,
  платежи и логистика через партнёров.
- **5-летний TCO ex-транзакций:** A — $6,5M, B — $9,2M, C — $20,2M.
- **Стоимость заказа (год 2):** A — $0,48, B — $0,59, C — $1,39.
- **Цена ошибки:** построить под 10M и получить 50k —
  потеря ~$13–16M; построить маленькое и получить 3,5M — переделка ~$3–5M + 6–12 месяцев задержки.
- **Позиция CTO рассмотрена по существу:** Kubernetes/CNCF/Go принимаются; Oracle, 40–50 сервисов, multi-region
  active-active, RPO 0, build-not-buy, multi-cloud — аргументированно откладываются до post-MVP, с числами.
- **Late binding:** точка пересмотра — 500k активных пользователей, 2M заказов/квартал или команда >10 человек.