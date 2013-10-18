Marks the variable as safe and removes the auto-escape function, only useful if you turned auto-escaping on
```php
safe(mixed $var)
```
* **var** : the variable to pass through untouched

##Example
```html
{auto_escape on}
{safe $user}
{/auto_escape}
```