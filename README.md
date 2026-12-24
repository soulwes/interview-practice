# Практика к собеседованиям по Python, SQL и ML

Начните с **tasks**. В каждой тетради есть условие, пример и проверка. Файлы с такими же именами в **solutions** содержат готовый код, объяснение и результаты запуска. Упражнения рассчитаны на CPU. SQL выполняется в SQLite в памяти.

Запуск в активном окружении Python 3.10–3.12 из корня проекта

```sh
python -m pip install -r requirements.txt
python -m jupyter lab
```

GitHub показывает тетради для чтения. Для запуска скачайте архив репозитория, распакуйте его и откройте Jupyter. Если файлы уже получены вместе с учебниками, откройте папку interview-practice.

## I. Python, алгоритмы и SQL

| Глава | Практика | Задачи | Разбор |
|---|---|---|---|
| 01 | Типы и коллекции | [Открыть](tasks/01-python-sql/01-types.ipynb) | [Решение](solutions/01-python-sql/01-types.ipynb) |
| 02 | Стоимость операций | [Открыть](tasks/01-python-sql/02-complexity.ipynb) | [Решение](solutions/01-python-sql/02-complexity.ipynb) |
| 03 | Функции, копии и итераторы | [Открыть](tasks/01-python-sql/03-functions.ipynb) | [Решение](solutions/01-python-sql/03-functions.ipynb) |
| 04 | Поиск пары с заданной суммой | [Открыть](tasks/01-python-sql/04-count_pairs.ipynb) | [Решение](solutions/01-python-sql/04-count_pairs.ipynb) |
| 05 | Отрезки массива и границы поиска | [Открыть](tasks/01-python-sql/05-subcount.ipynb) | [Решение](solutions/01-python-sql/05-subcount.ipynb) |
| 06 | Очередь, куча и динамическое программирование | [Открыть](tasks/01-python-sql/06-route.ipynb) | [Решение](solutions/01-python-sql/06-route.ipynb) |
| 07 | SQL с нуля | [Открыть](tasks/01-python-sql/07-sql.ipynb) | [Решение](solutions/01-python-sql/07-sql.ipynb) |
| 08 | Как соединять таблицы без двойного счёта | [Открыть](tasks/01-python-sql/08-revenue.ipynb) | [Решение](solutions/01-python-sql/08-revenue.ipynb) |
| 09 | Оконные функции, сессии и возвраты | [Открыть](tasks/01-python-sql/09-sessions.ipynb) | [Решение](solutions/01-python-sql/09-sessions.ipynb) |

## II. От данных к моделям

Номера тетрадей отличаются от номеров глав. В каждой строке есть ссылка на условие и на разбор.

| Глава учебника | Тетради |
|---|---|
| 1. Данные и проверка | 01, 03, 11 |
| 2. Регрессия | 04, 05, 06 |
| 3. Классификация | 02, 07, 08 |
| 4. Деревья и ансамбли | 09, 10 |
| 5. A/B-тесты | 13, 14 |
| 6. PyTorch | 15, 15A |
| 7. Текст и Transformer | 16, 17, 18, 19 |
| 8. Языковые модели и сжатие | 19A, 24, 25 |
| 9. RAG | 20, 20B |
| 10. Рекомендации | 12, 21, 22, 23 |

| Тетрадь | Практика | Задачи | Разбор |
|---|---|---|---|
| 01 | Добавляем город к заказам без потерь и дублей | [Открыть](tasks/02-machine-learning/01-enrich.ipynb) | [Решение](solutions/02-machine-learning/01-enrich.ipynb) |
| 02 | Условная вероятность и точность оценок | [Открыть](tasks/02-machine-learning/02-posterior.ipynb) | [Решение](solutions/02-machine-learning/02-posterior.ipynb) |
| 03 | Как проверить прогноз на будущих данных | [Открыть](tasks/02-machine-learning/03-split.ipynb) | [Решение](solutions/02-machine-learning/03-split.ipynb) |
| 04 | Регрессия и цена ошибки | [Открыть](tasks/02-machine-learning/04-best_time.ipynb) | [Решение](solutions/02-machine-learning/04-best_time.ipynb) |
| 05 | Линейная регрессия и градиентный спуск | [Открыть](tasks/02-machine-learning/05-grad.ipynb) | [Решение](solutions/02-machine-learning/05-grad.ipynb) |
| 06 | Почему модель переобучается | [Открыть](tasks/02-machine-learning/06-decompose.ipynb) | [Решение](solutions/02-machine-learning/06-decompose.ipynb) |
| 07 | Как модель оценивает вероятность | [Открыть](tasks/02-machine-learning/07-bce.ipynb) | [Решение](solutions/02-machine-learning/07-bce.ipynb) |
| 08 | Как оценить классификатор и выбрать порог | [Открыть](tasks/02-machine-learning/08-auc.ipynb) | [Решение](solutions/02-machine-learning/08-auc.ipynb) |
| 09 | Решающие деревья и случайный лес | [Открыть](tasks/02-machine-learning/09-stump.ipynb) | [Решение](solutions/02-machine-learning/09-stump.ipynb) |
| 10 | Как работает градиентный бустинг | [Открыть](tasks/02-machine-learning/10-update.ipynb) | [Решение](solutions/02-machine-learning/10-update.ipynb) |
| 11 | Как подбирать настройки модели | [Открыть](tasks/02-machine-learning/11-tune.ipynb) | [Решение](solutions/02-machine-learning/11-tune.ipynb) |
| 12 | Как искать структуру в данных без меток | [Открыть](tasks/02-machine-learning/12-reconstruct.ipynb) | [Решение](solutions/02-machine-learning/12-reconstruct.ipynb) |
| 13 | Как рассчитать длительность A/B-теста | [Открыть](tasks/02-machine-learning/13-plan.ipynb) | [Решение](solutions/02-machine-learning/13-plan.ipynb) |
| 14 | Как принимать решение по A/B-тесту | [Открыть](tasks/02-machine-learning/14-ctr_ci.ipynb) | [Решение](solutions/02-machine-learning/14-ctr_ci.ipynb) |
| 15 | Как PyTorch обучает нейронную сеть | [Открыть](tasks/02-machine-learning/15-one_step.ipynb) | [Решение](solutions/02-machine-learning/15-one_step.ipynb) |
| 15A | PyTorch с нуля | [Открыть](tasks/02-machine-learning/15A-PyTorch.ipynb) | [Решение](solutions/02-machine-learning/15A-PyTorch.ipynb) |
| 16 | Как представить текст числами | [Открыть](tasks/02-machine-learning/16-features.ipynb) | [Решение](solutions/02-machine-learning/16-features.ipynb) |
| 17 | Как Transformer связывает слова в тексте | [Открыть](tasks/02-machine-learning/17-attend.ipynb) | [Решение](solutions/02-machine-learning/17-attend.ipynb) |
| 18 | Почему модель не должна видеть будущее | [Открыть](tasks/02-machine-learning/18-causal.ipynb) | [Решение](solutions/02-machine-learning/18-causal.ipynb) |
| 19 | Тексты разной длины в одном батче | [Открыть](tasks/02-machine-learning/19-next_loss.ipynb) | [Решение](solutions/02-machine-learning/19-next_loss.ipynb) |
| 19A | Языковая модель с нуля | [Открыть](tasks/02-machine-learning/19A-NLP.ipynb) | [Решение](solutions/02-machine-learning/19A-NLP.ipynb) |
| 20 | Поиск по косинусному сходству | [Открыть](tasks/02-machine-learning/20-retrieve.ipynb) | [Решение](solutions/02-machine-learning/20-retrieve.ipynb) |
| 20B | RAG. Проверка поиска и ответа | [Открыть](tasks/02-machine-learning/20B-RAG.ipynb) | [Решение](solutions/02-machine-learning/20B-RAG.ipynb) |
| 21 | Как выбрать кандидатов для рекомендаций | [Открыть](tasks/02-machine-learning/21-merge_sources.ipynb) | [Решение](solutions/02-machine-learning/21-merge_sources.ipynb) |
| 22 | Ранжирование и качество первых позиций | [Открыть](tasks/02-machine-learning/22-ndcg.ipynb) | [Решение](solutions/02-machine-learning/22-ndcg.ipynb) |
| 23 | Как разбирать результат запуска модели | [Открыть](tasks/02-machine-learning/23-report.ipynb) | [Решение](solutions/02-machine-learning/23-report.ipynb) |
| 24 | Квантизация по таблице уровней | [Открыть](tasks/02-machine-learning/24-quantize.ipynb) | [Решение](solutions/02-machine-learning/24-quantize.ipynb) |
| 25 | LoRA и проверка обратного прохода | [Открыть](tasks/02-machine-learning/25-lora.ipynb) | [Решение](solutions/02-machine-learning/25-lora.ipynb) |

## Устная проверка и ревью кода

[12 вопросов](tasks/quick-check.md) и [объяснения](solutions/quick-check.md). В конце тетрадей 18 и 19 второго тома есть отдельные задачи на поиск ошибок в Transformer и collator.
