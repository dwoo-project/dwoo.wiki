Formats a date
```php
date_format([string $value = 'now', [ string $format = 'M n, Y', [ int $timestamp = 0, [int $timeZone = 2047, [string $modify = '']]]]]) 
```
* **value** : a date/time string, as a datetime formats or whatever the class `\DateTime` can support
* **format** : output format, see http://www.php.net/manual/en/function.date.php for details
* **timestamp** : a valid timestamp value (int) needed
* **timeZone** : a datetimezone supported by the `\DateTimeZone` class
* **modify** : Alters the timestamp, see http://www.php.net/manual/en/datetime.modify.php for details

##Example:
```html
{$.now}
{date_format value="now" format="Y-m-j"}
{date_format format="m/d/y" timestamp=$.now modify="+150 day"}
{date_format "1994-3-15 10:24:22"}
```

##Output:
```
1382017201.358
2013-10-17
03/16/14
Mar 3, 1994
```