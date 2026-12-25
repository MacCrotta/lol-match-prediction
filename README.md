https://www.kaggle.com/datasets/bobbyscience/league-of-legends-diamond-ranked-games-10-min - ссылка на датасет в Kaggle
# League of Legends — предсказание победы по первым 10 минутам

**Задача:** бинарная классификация (`blueWins`: 1 — победа синей команды, 0 — поражение).

**Данные:** ~9879 рейтинговых игр (Diamond–Master), 38 признаков за первые 10 минут.
Источник: [Kaggle — League of Legends Diamond Ranked Games (10 min)](https://www.kaggle.com/datasets/bobbyscience/league-of-legends-diamond-ranked-games-10-min)

**Модели:**
- Dummy (most_frequent) — baseline
- Logistic Regression — линейный baseline
- Random Forest (200 деревьев)
- SVM с RBF-ядром

**Результаты:** все не-Dummy модели дают accuracy ~0.71–0.72, ROC-AUC ~0.78–0.81.
По совокупности качества, скорости и интерпретируемости лучший практический выбор — **Logistic Regression**.

**Файлы:**
- `LoL10minsDiamond.ipynb` — основной ноутбук
- `lol_results.csv` — таблица метрик