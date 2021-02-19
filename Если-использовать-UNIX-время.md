_**ВАЖНО! **_ 
Для операция возвращающих несколько значений использовать _**this.dao.all**_  

## Выдать список уникальных дат
на лету преобразуя знач-я столбца utime в дату
```SQL
SELECT DISTINCT date(datetime(utime/1000, 'unixepoch','localtime')) AS dates
FROM events
ORDER BY utime
```
AS **dates** - название возвращаемого столбца (иначе он буде называться _date(datetime(utime/1000, 'unixepoch','localtime'))_)

## Получение списка строк соответствующих заданной дате:
```SQL
SELECT *
FROM events
WHERE date(datetime(utime/1000, 'unixepoch','localtime')) = '2021-02-18'
```
* в аргументе **'**2021-02-18**'** обязательно нужны ковычки, вот так 2021-02-18 не работает

## Подсчитать сколько строк удовлетворяет условию
ключевое слово _COUNT_
```SQL
SELECT COUNT(DISTINCT time(datetime(utime/1000, 'unixepoch','localtime'))) AS dates
FROM events
ORDER BY utime
```