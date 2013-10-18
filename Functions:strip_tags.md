Removes all html tags
```php
strip_tags(string $value, [ bool $addspace = true ])
```
* **value* : the string to process
* **addspace** : if true, a space is added in place of every removed tag

##Example
```html
{strip_tags "foo<strong>bold</strong>bar"}
{strip_tags "foo<strong>bold</strong>bar" false}
```

##Output
```
foo bold bar
fooboldbar
```