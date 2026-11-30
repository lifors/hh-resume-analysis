# Анализ резюме из HeadHunter

Решение находится в [Jupyter Notebook](hh-resume-analysis.ipynb). В нём выполнены задания 2.1–5.6. Под каждым графиком есть краткий вывод.

## Данные и запуск

1. Откройте [файл резюме на Google Drive](https://drive.google.com/file/d/1Kb78mAWYKcYlellTGhIjPI-bCcKbGuTn/view). Сохраните CSV как `data/dst-3.0_16_1_hh_database.csv`. Если файл уже есть, то положите его по этому пути.
2. Курсы валют лежат в `data/ExchangeRates.csv`. Копия соответствует структуре [выгрузки курса](https://lms-cdn.skillfactory.ru/assets/courseware/v1/15abf80f45a2f3e93c3274101b451c67/asset-v1:skillfactory+MIFIML-1sem+2026+type@asset+block/ExchangeRates.zip). Источник использованной копии — [ExchangeRates.csv](https://github.com/Alla-Kr/HH_analysis/blob/main/ExchangeRates.csv).
3. Установите библиотеки `numpy`, `pandas` и `plotly`. Откройте ноутбук из корня проекта и выполните ячейки по порядку.

Исходный CSV внесён в `.gitignore`. Готовые HTML-графики лежат в `plots/`. На GitHub скачайте требуемый HTML и откройте его в браузере. Для загрузки Plotly с CDN нужен доступ к инету.

## Графики

- [Возраст](plots/04-01-age.html)
- [Стаж](plots/04-02-experience.html)
- [Желаемая зарплата](plots/04-03-salary.html)
- [Медианная зарплата и образование](plots/04-04-education.html)
- [Распределение зарплат по городам](plots/04-05-cities.html)
- [Медианная зарплата и готовность к поездкам](plots/04-06-mobility.html)
- [Зарплата, возраст и образование](plots/04-07-heatmap.html)
- [Возраст и стаж](plots/04-08-age-experience.html)
- [Выбросы по логарифму возраста](plots/05-06-log-age.html)
