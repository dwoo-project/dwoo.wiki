Converts line breaks into `<br />` tags
```php
nl2br(string $value)
```
* **value** : the string to process

##Example
```html
{nl2br("string
breaking")}
```

##Output
```
string<br />
breaking
```