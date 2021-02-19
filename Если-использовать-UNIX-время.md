## Если ничего не менять

## Выдать список уникальных дат
на лету преобразуя знач-я столбца utime в дату
```SQL
SELECT DISTINCT date(datetime(utime/1000, 'unixepoch','localtime'))
FROM events
ORDER BY utime
```

## Получение списка строк соответствующих заданной дате:
```SQL
SELECT *
FROM events
WHERE date(datetime(utime/1000, 'unixepoch','localtime')) = '2021-02-18'
```