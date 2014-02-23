Counts the characters in a string
```php
countCharacters(string $value, [ bool $count_spaces = false ])
```
* **value** : the string to process
* **count_spaces** : if true, the white-space characters are counted as well

##Example:
```html
{countCharacters('ab cd')}
{countCharacters('ab cd', true)}
```

##Output:
```
4
5
```