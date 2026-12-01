# Единица рандомизации, воздействия и анализа

**Тип** — Критерий

Назначение пользователя, аккаунта или другой единицы влияет на то, кто видит один вариант и какие наблюдения статистически зависимы. Сессии одного назначенного пользователя не равны независимым участникам.

## Как использовать

- **Когда** — Продукт работает на нескольких устройствах, в общих аккаунтах или в сети пользователей.
- **Как** — Выберите уровень, на котором воздействие остаётся устойчивым и ограничено. Опишите единицу метрики и посчитайте неопределённость с учётом группировки. Отдельно оцените, какие взаимодействия пересекают варианты.
- **Ожидаемый результат** — Дизайн и оценка дисперсии соответствуют реальному распределению воздействия.

## Источники

- [Trustworthy Online Controlled Experiments](../books/trustworthy-online-controlled-experiments_knowledge.md), гл. 14 «Choosing a Randomization Unit», «Randomization Unit and Analysis Unit» и «User-level Randomization».
- [Trustworthy Online Controlled Experiments](../books/trustworthy-online-controlled-experiments_knowledge.md), гл. 18 «Variance Estimation and Improved Sensitivity: Pitfalls and Solutions», «Ratio Metrics. When Analysis Unit Is Different from Experiment Unit».

## Связи

- [Утечка эффекта между вариантами](ab-interference.md)
- [Снижение шума с данными до эксперимента](ab-variance-reduction.md)
- [Дизайн A/B-теста от решения до мощности](ab-experiment-design.md)
