Counts the characters in a string
```php
count_characters(string $value, [ bool $count_spaces = false ])
```
* **value** : the string to process
* **count_spaces** : if true, the white-space characters are counted as well

##Example:
```html
{count_characters('ab cd')}
{count_characters('ab cd', true)}
```

##Output:
```
4
5
```