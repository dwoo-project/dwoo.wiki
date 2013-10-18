Replaces all white-space characters with the given string
```php
whitespace(string $value, [ string $with = ' '])
```
* **value** : the text to process
* **with** : the replacement string, note that any number of consecutive white-space characters will be replaced by a single replacement string

##Example
```html
{"a    b  c        d\ne"|whitespace}
```

##Output
```
a b c d e
```