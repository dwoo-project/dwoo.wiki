Extends another template, read more about template inheritance for details and examples.
```php
extends(string $file)
```
* **file** : the template (resource name) to extend

> **Note:** You cannot extends a parent template using `../`. However to refer to the root directory you can use `./`.

##Example:
```
{extends "base.tpl"}
```