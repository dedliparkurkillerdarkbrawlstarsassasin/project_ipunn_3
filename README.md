# Классификация типов ткани на патчах H&E · Вариант 3

Памятка для устной защиты — `Defense_03.pdf`. Главный файл для сдачи — `PathMNIST_03.ipynb`. В нём сохранены выполненные ячейки, численные ответы, графики и выводы. Заполните строку с именем и группой в первой ячейке. Версия `PathMNIST_03.html` открывается в браузере без Jupyter. Щёлкните по заголовку ячейки, чтобы развернуть её код.

## Быстрый запуск

В готовом Jupyter с установленными библиотеками откройте ноутбук и выполните все ячейки с перезапуском ядра. Для Google Colab загрузите только ноутбук и выберите «Среда выполнения → Выполнить все». При отсутствии данных рядом с файлом ноутбук загружает их с Zenodo. В случае нестабильного соединения поместите исходный файл `data/pathmnist.npz` из архива в папку `data` рабочего каталога. Авторизация на Zenodo не требуется.

## Повторение на компьютере

Распакуйте архив целиком. Следующие команды выполняются в каталоге, где лежит ноутбук. Использован Python 3.14.4, Linux x86-64 и CPU-версия PyTorch. Интернет нужен только для установки библиотек, если данные уже распакованы. На другом оборудовании время и последние знаки метрик могут различаться.

### Linux, bash или zsh

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install torch==2.16.0 --index-url https://download.pytorch.org/whl/cpu
python -m jupyter nbconvert --to notebook --execute PathMNIST_03.ipynb --output Repeat.ipynb --ExecutePreprocessor.timeout=3600
```

### Windows, PowerShell

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip install torch==2.16.0 --index-url https://download.pytorch.org/whl/cpu
.\.venv\Scripts\python.exe -m jupyter nbconvert --to notebook --execute PathMNIST_03.ipynb --output Repeat.ipynb --ExecutePreprocessor.timeout=3600
```

Для интерактивного просмотра в установленном окружении можно дополнительно выполнить `python -m pip install jupyterlab` и `python -m jupyter lab`. Версии библиотек проверяются в начале ноутбука. Если работаете в готовой среде, допускаются версии, удовлетворяющие этой проверке.

Файл `Repeat.ipynb` создаётся с новыми выводами. Каталог `results/` при каждом запуске обновляется. Копию исходных результатов можно извлечь из архива повторно.

## Состав результатов

- `metrics.csv`, `intervals.csv` и `paired.csv` — тестовые метрики, условные интервалы на уровне патчей и парные разности.
- `predictions.csv` и `scores.npz` — метки и оценки классов для 7 180 тестовых изображений. ID совпадает с индексом test в NPZ, нумерация с нуля.
- `splits.csv` — использованные строки исходного набора с кодом класса и SHA-256 изображения. Идентификаторов пациентов или стёкол в PathMNIST нет.
- `ablations.csv`, `val_color.csv`, `val_features.csv` и `history.csv` — результаты на валидации и история обучения. `timing.csv` содержит раздельные замеры времени.
- `cnn.pt` — веса лучшей по валидации сети, средние и стандартные отклонения каналов, порядок классов и номер эпохи. Архитектуру задаёт функция `make_net()`. Код восстановления приведён в последней исполняемой ячейке.
- `config.json` — окружение и выбранные параметры. `cm_*.csv`, `classification_report.csv`, `f1_by_class.csv` и `cases.csv` — подробные сведения об ошибках. Иллюстрации продублированы в PNG.

## Данные и атрибуция

Включён исходный файл PathMNIST без изменений. Распространяется на условиях [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Графики, карты энергий и сетки иллюстраций созданы при обработке этих данных. Источники и использование OpenAI Codex описаны в ноутбуке.

* Yang J., Shi R., Wei D., Liu Z., Zhao L., Ke B., Pfister H., Ni B. [MedMNIST v2](https://doi.org/10.1038/s41597-022-01721-8), Scientific Data, 2023. [Данные на Zenodo](https://zenodo.org/records/10519652). MD5 файла `a8b06965200029087d5bd730944a56c1`.
* Kather J. N., Halama N., Marx A. [100,000 histological images of human colorectal cancer and healthy tissue](https://doi.org/10.5281/zenodo.1214456), 2018. [Статья об исходном исследовании](https://doi.org/10.1371/journal.pmed.1002730).

Результат учебный. Оценки относятся к отдельным патчам и не позволяют делать клинические выводы о пациентах.
