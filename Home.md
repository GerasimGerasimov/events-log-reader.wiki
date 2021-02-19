## Welcome to the events-log-reader wiki!

# вопросы с датой временем
utime можно перевести в дату SQL
```SQL
SELECT DATETIME(ROUND(utime / 1000), 'unixepoch') AS isodate FROM events
```
Время переведётся в текстовый формат 2021-02-18 04:06:59  
Можно добавить параметр 'localtime', будет время с GMT как но ПК юзера 
```SQL
SELECT DATETIME(ROUND(utime / 1000), 'unixepoch', 'localtime') AS isodate FROM events
```