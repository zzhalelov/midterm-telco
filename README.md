# Прогноз оттока клиентов телеком-компании (Telco Customer Churn)

**Задача.** Бинарная классификация: уйдёт ли клиент (`Churn`, 1 или 0). Метрика: `accuracy`.

**Данные.** [Telco Customer Churn](https://raw.githubusercontent.com/IBM/telco-customer-churn-on-icp4d/master/data/Telco-Customer-Churn.csv), 7 043 строки, 21 столбец. Одна строка — один клиент.

## Статус

Этап 1 выполнен: данные проверены на дубли и невозможные значения, обработаны скрытые пропуски в `TotalCharges`, проведено EDA, написана функция `clean` и сохранён `data/telco\_clean.csv`.
