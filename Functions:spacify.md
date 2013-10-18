Adds spaces (or the given character(s)) between every character of a string
```php
spacify(string $value, [ $space_char = ' ' ])
```
* **value** : the string to process
* **space_char** : the character(s) to insert between each character

##Example
```html
{spacify 'abcd'}
{spacify 'abcd' '-'}
```

##Output
```
a b c d
a-b-c-d
```