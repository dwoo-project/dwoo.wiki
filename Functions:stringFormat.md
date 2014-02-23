Formats a string using the sprintf function
```php
stringFormat(string $value, string $format)
```
* **value** : the string to format
* **format** : the format to use, see sprintf() for details

##Example
```html
{stringFormat('23.5787446', "%.2f")}
{stringFormat('23.5787446', "%d")}
```

##Output
```
23.58
23
```

