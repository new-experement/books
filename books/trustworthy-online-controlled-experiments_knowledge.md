# Trustworthy Online Controlled Experiments

**Издание** — Ron Kohavi, Diane Tang и Ya Xu. *Trustworthy Online Controlled Experiments. A Practical Guide to A/B Testing*. Cambridge University Press, 2020.

**Указатели** — Главы и точные названия разделов по оглавлению и тексту EPUB.

## Главная идея

A/B-тест полезен, если вопрос сформулирован до запуска, распределение создаёт сопоставимые группы, а измерение сохраняет их сопоставимость. Практическое решение учитывает масштаб эффекта, защитные метрики и условия переноса результата.

Примеры объёма, длительности и порогов относятся к условиям отдельных задач. Успешный тест отвечает на вопрос об указанной популяции, вариантах и измерениях.

## Карта книги

| Раздел | На что перейти |
| --- | --- |
| Preface | Назначение книги и способы чтения для разных ролей. |
| **I. Introductory Topics for Everyone** |  |
| Гл. 1. Introduction and Motivation | Основы причинного сравнения, требования к полезному эксперименту и связь со стратегией. |
| Гл. 2. Running and Analyzing Experiments | [Дизайн A/B-теста от решения до мощности](../ideas/ab-experiment-design.md) |
| Гл. 3. Twyman’s Law and Experimentation Trustworthiness | [Срок теста, размер эффекта и доверительный интервал](../ideas/ab-uncertainty-and-peeking.md), [Необычно сильный эффект как повод проверить измерение](../ideas/ab-twyman-diagnostics.md), [Как проверить, сохраняется ли эффект после привыкания](../ideas/ab-long-term-effects.md) |
| Гл. 4. Experimentation Platform and Culture | Зрелость экспериментальной культуры, инструменты запуска и варианты построения платформы. |
| **II. Selected Topics for Everyone** |  |
| Гл. 5. Speed Matters | Влияние производительности и дизайн экспериментов с замедлением. |
| Гл. 6. Organizational Metrics | [Критерий успеха эксперимента и защитные метрики](../ideas/ab-oec-and-guardrails.md) |
| Гл. 7. Metrics for Experimentation and the Overall Evaluation Criterion | [Критерий успеха эксперимента и защитные метрики](../ideas/ab-oec-and-guardrails.md) |
| Гл. 8. Institutional Memory and Meta-Analysis | [Журнал экспериментов с решениями и нулевыми эффектами](../ideas/ab-experiment-memory.md) |
| Гл. 9. Ethics in Controlled Experiments | [Риск, польза и данные до начала эксперимента](../ideas/ab-experiment-ethics.md) |
| **III. Complementary and Alternative Techniques to Controlled Experiments** |  |
| Гл. 10. Complementary Techniques | Роль анализа логов, исследований и опросов в постановке вопросов для экспериментов. |
| Гл. 11. Observational Causal Studies | [Причинный вывод при невозможности рандомизации](../ideas/ab-observational-causality.md) |
| **IV. Advanced Topics for Building an Experimentation Platform** |  |
| Гл. 12. Client-Side Experiments | [Логи назначения, воздействия и результата](../ideas/ab-instrumentation.md) |
| Гл. 13. Instrumentation | [Логи назначения, воздействия и результата](../ideas/ab-instrumentation.md) |
| Гл. 14. Choosing a Randomization Unit | [Единица рандомизации, воздействия и анализа](../ideas/ab-randomization-unit.md) |
| Гл. 15. Ramping Experiment Exposure: Trading Off Speed, Quality, and Risk | [Постепенное увеличение доли трафика по цели этапа](../ideas/ab-ramping-exposure.md) |
| Гл. 16. Scaling Experiment Analyses | Подготовка данных, расчёт и визуализация при большом числе экспериментов. |
| **V. Advanced Topics for Analyzing Experiments** |  |
| Гл. 17. The Statistics behind Online Controlled Experiments | [Срок теста, размер эффекта и доверительный интервал](../ideas/ab-uncertainty-and-peeking.md) |
| Гл. 18. Variance Estimation and Improved Sensitivity: Pitfalls and Solutions | [Единица рандомизации, воздействия и анализа](../ideas/ab-randomization-unit.md), [Снижение шума с данными до эксперимента](../ideas/ab-variance-reduction.md) |
| Гл. 19. The A/A Test | [A/A-проверка экспериментальной платформы](../ideas/ab-aa-tests.md) |
| Гл. 20. Triggering for Improved Sensitivity | [Триггерный анализ с сопоставимым правилом отбора](../ideas/ab-triggered-analysis.md) |
| Гл. 21. Sample Ratio Mismatch and Other Trust-Related Guardrail Metrics | [SRM. Проверка долей до интерпретации эффекта](../ideas/ab-sample-ratio-mismatch.md) |
| Гл. 22. Leakage and Interference between Variants | [Утечка эффекта между вариантами](../ideas/ab-interference.md) |
| Гл. 23. Measuring Long-Term Treatment Effects | [Как проверить, сохраняется ли эффект после привыкания](../ideas/ab-long-term-effects.md) |

## Связанные вопросы

- [Как понять, можно ли доверять A/B-тесту](../topics/trustworthy-experiments.md)
- [Как проверить, что продукт нужен, до крупной разработки](../topics/product-discovery-and-delivery.md)
- [Как оценить сроки и риски без излишнего оптимизма](../topics/forecasting-and-risk.md)
