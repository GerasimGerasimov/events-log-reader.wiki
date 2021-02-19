## Welcome to the events-log-reader wiki!

# вопросы с датой временем
utime можно перевести в дату SQL
```SQL
SELECT DATETIME(ROUND(utime / 1000), 'unixepoch') AS isodate FROM events
```