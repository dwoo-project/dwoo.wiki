Prints out a variable without any notice if it doesn't exist.
```php
optional(mixed $value)
```
* **value** : variable to print

##Example
```html
{optional $var}
```

##Output
```
(nothing if $var isn't defined, but no warning either)
```