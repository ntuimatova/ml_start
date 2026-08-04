# ml_start
## ДЗ2

**Home Credit Default Risk**
https://www.kaggle.com/competitions/home-credit-default-risk/

метрика соревнования - **ROC-AUC**

<img width="1521" height="400" alt="image" src="https://github.com/user-attachments/assets/6e76316b-37a2-445d-9d79-b0fe9b328dcb" />
примерно 4410 место из 7180 (61%)


### Ход экспериментов с моделями и признаками:
1) с данными только из application_train построила как baseline RandomForest, потом в качестве базовых моделей выбрала бустинги XGBoost и LightGBM 
2) далее кросс-валидация и подбор гиперпараметров (Randomized Search), но метрика упала с этими параметрами
3) пробные ансамбли: 
- блендинг (LGBM + XGB + RF -> LogReg) немного улучшился результат
- стекинг (LGBM + RF + LogReg + XGB -> LogReg) почти одинаковый результат с блендингом
4) сгенерировала новые признаки только из application_train 
5) усложнила стекинг до (GaussianNB + LGBM + XGB + LogReg + DecisionTree + LinearSVC + KNN -> LogReg), пробовала разные комбинации некоторые были сильно затратными по памяти и времени, так отказалась от RF и заменила SVM на LinearSVC
6) далее создала новые признаки из bureau и previos_application, базовые модели и финальная версия ансамбля показали результат лучше
7) добавила признаки из bureau_balance и POS_CASH_balance, ещё улучшились результаты у базовых моделей и ансамбля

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

3. Скачать датасет: https://www.kaggle.com/competitions/home-credit-default-risk/data
4. Распаковать csv-файлы в папку home_credit_default_risk

Нужные файлы:
- application_train.csv
- application_test.csv
- bureau.csv
- bureau_balance.csv
- previous_application.csv
- POS_CASH_balance.csv
5. В терминале ввести команду: 
```
jupyter notebook ml_start/hw2.ipynb
```
6. Запускать ячейки по порядку сверху вниз.
