# study-urfu-da-infosec

Домашние задания курса «Программные инструменты анализа данных в задачах ИБ» (УрФУ, осень 2026).

| ДЗ | Ветка |
|----|-------|
| ДЗ 1: постановка задачи, метрика, EDA (PhiUSIIL Phishing URL) | [hw1](../../tree/hw1) |
| ДЗ 2. Бейзлайны, подбор ансамбля и интерпретация | [hw2](../../tree/hw2) |

## Запуск

Проверено на Python 3.14.

```bash
python -m venv .venv
.venv/Scripts/activate        # Linux/macOS: source .venv/bin/activate
pip install -r requirements.txt
```

Данные в репозиторий не входят (около 57 МБ). Скачайте
[PhiUSIIL Phishing URL Dataset](https://archive.ics.uci.edu/dataset/967/phiusiil+phishing+url+dataset)
с UCI и распакуйте в `data/PhiUSIIL_Phishing_URL_Dataset.csv`.

Откройте `eda.ipynb` для ДЗ 1 или `model.ipynb` для ДЗ 2. Чтобы повторить
все вычисления ДЗ 2 и сохранить результаты в ноутбуке, выполните из корня проекта:

```bash
python -m nbconvert --to notebook --execute --inplace --ExecutePreprocessor.timeout=900 model.ipynb
```
