Assigns a value to a variable
```php
assign(mixed $value, string $var)
```
* **value** : the value that you want to save
* **var** : the variable name (without the leading $)

##Example :
```html
{assign 'test string' myVar}
Variable contains: {$myVar}
```

##Output:
```html
Variable contains: test string
```


##Note that
this plugin was mostly provided for smarty compatibility, it is easier to do it with the = operator, just as in any language, using :

```html
{$myVar='test string'}
```