Formats a string using the sprintf function
```php
string_format(string $value, string $format)
```
* **value** : the string to format
* **format** : the format to use, see sprintf() for details

##Example
```html
{string_format('23.5787446', "%.2f")}
{string_format('23.5787446', "%d")}
```

##Output
```
23.58
23
```

