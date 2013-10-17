Concatenates any number of variables or strings fed into it
```php
cat(array $rest)
```
* **rest** : two or more strings that will be merged into one.


##Example:
```html
{$a='abc'}
{$d='def'}
{$g='ghi'}
{cat $a $d $g}
```

##Output:
```
abcdefghi
```