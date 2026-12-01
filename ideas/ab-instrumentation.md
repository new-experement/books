# Логи назначения, воздействия и результата

**Тип** — Методика

Данные об участии нужны для причинной интерпретации. Клиентские события могут приходить с задержкой и зависеть от версии, состояния сети или самого изменения.

## Как использовать

- **Когда** — Показатели расходятся по системам или запросы пользователя идут с разных устройств.
- **Как** — Задайте идентификаторы и смысл событий назначения, первого возможного воздействия и результата. Проверьте дубликаты, задержку, потерю событий и одинаковое измерение по вариантам. Сверьте отправленные и принятые данные.
- **Ожидаемый результат** — Можно восстановить участие и понять, где меняется поведение, а где — наблюдаемость.

## Источники

- [Trustworthy Online Controlled Experiments](../books/trustworthy-online-controlled-experiments_knowledge.md), гл. 12 «Client-Side Experiments», «Implications for Experiments», «Implication #2: Expect a Delayed Logging and Effective Starting Time» и «Implication #4: Triggered Analysis May Need Client-Side Experiment Assignment Tracking».
- [Trustworthy Online Controlled Experiments](../books/trustworthy-online-controlled-experiments_knowledge.md), гл. 13 «Instrumentation», «Client-Side vs. Server-Side Instrumentation» и «Processing Logs from Multiple Sources».

## Связи

- [SRM. Проверка долей до интерпретации эффекта](ab-sample-ratio-mismatch.md)
- [Измерение пути от изменения до результата](torres-outcome-instrumentation.md)
- [Наблюдаемость и проверка мобильного выпуска](project-mobile-release-check.md)
