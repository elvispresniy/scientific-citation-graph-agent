# Генерация поисковых задач и агентная навигация по графу научных цитирований

**Search Task Generation and Agentic Navigation over Scientific Citation Graphs**

| Участник | Роль |
|---|---|
| Гуляков Никита Сергеевич | Автор |
| Ищенко Роман Валерьевич | Научный руководитель |

## Задача и метод

Статьи об одном научном механизме могут использовать разные термины.
Фабрика выделяет в графе цитирований группы статей с общим научным
аспектом, формулирует по ним поисковые вопросы и проверяет ответы по
полным текстам.

Получен набор из 45 поисковых вопросов с размеченными целевыми статьями.
Набор позволяет сравнивать методы поиска по доле найденных целей.

## Статья и результаты

- [PDF статьи](paper/article.pdf)
- [Исходник статьи](paper/main.tex)
- [Результаты и состав опубликованных данных](research/results/README.md)
- [Таблица исходных и описательных вопросов](research/factory-e2e/question-status-20261115/questions-status.md)
- [Эксперимент с числом компонент LSA](research/lsa-complexity-20261119/README.md)
- [Обзор литературы](LINKREVIEW.md)
- [Описание фабрики](research/factory-pipeline.md)
- [Реестр решений](research/factory-experiment-registry.md)
- [Проверка готовности к рецензированию от 19 ноября 2026](research/article-review-20261119/readiness.md)
- [Статус домашних заданий](HOMEWORK_STATUS.md)

![Ошибка поиска от числа компонент LSA](paper/figures/lsa-complexity.png)

При фиксированном top-20 на 33 исходных вопросах увеличение размерности
LSA с 32 до 256 снизило среднюю долю пропущенных кандидатных целей
с 56,9% до 26,1%. Полоса показывает стандартное отклонение между вопросами.
Это разработочная выборка с модельной разметкой ограниченных пулов.

## Пятиминутный доклад

[Презентация (PDF)](slides/five-minute.pdf) · [Исходник (HTML)](slides/five-minute.html) · [Текст выступления](slides/five-minute-talk.md)

## Однослайдовый доклад

[![Основная идея работы](slides/one-slide.png)](slides/one-slide.pdf)

[PDF](slides/one-slide.pdf) · [LaTeX](slides/one-slide.tex) ·
[Текст выступления](slides/one-slide-talk.md)

## Код и воспроизведение

[Описание кода и зависимостей](code/README.md).
[Единый запуск фабрики](research/factory-e2e/README.md).

Построение графиков по опубликованным результатам:

```sh
python3 -m pip install -r code/requirements.txt
python3 code/plot_lexical_results.py
python3 code/plot_search_coverage.py
python3 code/plot_lsa_complexity.py --results research/lsa-complexity-20261119/run-001/results.json
```

Для повторного запуска нужны версии графа, индекса и полных текстов,
зафиксированные в манифестах. Графики по опубликованным сводкам строятся
без обращения к языковой модели. Ранги и полнотекстовые метки поздних
сравнений хранятся в локальном архиве.

Для запуска генераций скопируйте нужные профили из
[configs/examples](code/graph_pilot/configs/examples/README.md) в каталог
конфигураций и задайте свой сервер. Ключ передаётся через
GRAPH_LLM_API_KEY или локальное хранилище, указанное в документации.

Проверка кода после установки зависимостей и словаря WordNet:

```sh
python3 -m pip install -r code/graph_pilot/requirements-step2.txt pytest
mkdir -p research/terminology-pilot/fulltext-cache/nltk_data/corpora
curl -fL https://raw.githubusercontent.com/nltk/nltk_data/gh-pages/packages/corpora/wordnet.zip -o research/terminology-pilot/fulltext-cache/nltk_data/corpora/wordnet.zip
PYTHONPATH=code python3 -m pytest code/graph_pilot/tests research/factory-e2e/tests -q
```

Проверка нормализации требует WordNet с контрольной суммой из
research/terminology-pilot/metric-config.v1.json. Тесты необязательного
нативного модуля и локальных исторических записей пропускаются при
отсутствии соответствующих файлов.

## Структура

- code/ — вычисления, визуализация, промпты и тесты.
- paper/ — статья и рисунки.
- research/ — методология, решения и отобранные результаты.
- slides/ — однослайдовый и пятиминутный доклады с исходниками.

Лицензия кода — [MIT](LICENSE).
