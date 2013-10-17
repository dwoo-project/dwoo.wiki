Reads a file
```php
fetch(string $file, [ string $assign = null ])
```
* **file** : path or URI of the file to read (however reading from another website is not recommended for performance reasons)
* **assign** : if set, the file will be saved in this variable instead of being output

##Example
```html
{fetch 'http://php.net'}
```

##Output
This will output the content of the site in your template (without display any `iframe`)