# my-first-paper-cu
Отчет по научной работе для курсу в цу

## Статья

**Точность прогноза и восстановление взаимодействий в регрессии на булевом кубе.** На синтетических ландшафтах с известными взаимодействиями сравниваются точность прогноза и способность моделей восстановить знак этих взаимодействий. [PDF](Landscape_research/Нахамкин%20Константин.pdf) · [Текст с рисунком](Landscape_research/article.md) · [Исходники LaTeX](Landscape_research/article-iclr.zip)

## Эксперименты

| Серия | Что проверялось | Материалы |
| --- | --- | --- |
| Пилот на измеренной яркости белка | Сравнение KAN и MLP на 20 разбиениях ландшафта с 13 позициями | [Ноутбук](fluorescence-pilot/KAN_vs_MLP.ipynb) · [Сводная таблица](fluorescence-pilot/summary.csv) |
| Первая синтетическая серия | 480 условий на полиномиальных, NK- и модульных ландшафтах, 9 920 обученных предикторов | [Итоговый ноутбук](.scratch/synthetic-kan/main-series.ipynb) · [Таблицы](.scratch/synthetic-kan/main-results/tables/) · [Графики](.scratch/synthetic-kan/main-results/figures/) |
| Основное сравнение для статьи | 342 условия на 12 ландшафтах со 100 и 300 позициями | [Ноутбук сравнения](Landscape_research/comparison.ipynb) · [Таблицы](Landscape_research/comparison-results/tables/) · [Проверка результатов](Landscape_research/verify-comparison.ipynb) |

Проверку 342 условий можно повторить на сохранённых данных, выполнив `verify-comparison.ipynb` в каталоге `Landscape_research`. Версии библиотек зафиксированы в [файле окружения](Landscape_research/comparison-results/environment.json). В опубликованных метаданных пути к домашнему каталогу заменены переносимыми. Идентификаторы запусков относятся к исходным записям окружения.

Для повторной калибровки на измеренной яркости скачайте таблицу `41467_2019_12130_MOESM7_ESM.xlsx` и укажите путь к ней в переменной окружения `LANDSCAPE_REFERENCE_XLSX`. [Исходная таблица](https://github.com/amirmohan/epistatic-net/blob/4af08370e814ba74d074aa2deccae3435be9187e/41467_2019_12130_MOESM7_ESM.xlsx) · [Публикация с измерениями](https://doi.org/10.1038/s41467-019-12130-8)
