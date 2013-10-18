Formats a given filesize in bytes into a human readable filesize
```php
format_size($size)
```
* **size** : the filesize in bytes

##Example
```html
{"123"|format_size}
{"2049"|format_size}
{"123456"|format_size}
{"5000000"|format_size}
```

##Output
```
123 Byte
2 KB
121 KB
5 MB
```