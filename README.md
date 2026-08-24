# ml_start
## дз3

Пет-проект по предсказанию цены авиабилета (регрессия) на датасете индийских внутренних рейсов. Метрики - RMSE, R2

Источник данных: [Flight Price Prediction](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction) (Clean Dataset - основной, Economy + Business - для EDA).

### Инструкция по воспроизведению:
1. Установить зависимости:
```
python -m venv venv
#Windows:
venv\Scripts\activate
#Linux/macOS:
source venv/bin/activate
pip install -r requirements.txt
```

3. Скачать датасет (файлы: Clean_Datast.csv, economy.csv, business.csv) в директорию проекта
4. В терминале ввести команду: 
```
jupyter notebook research.ipynb
```
5. Запускать ячейки по порядку сверху вниз.

### Результаты и краткие выводы 
- Лучшая модель - XGBoost. MLP работает хуже бустинга, что ожидаемо на табличных данных с небольшим количеством признаков, большая часть которых категориальные.
- Сильнее всего на качестве предсказания сказываются признаки: `class`, `days_left`, города вылета и назначения и авиакомпания.
