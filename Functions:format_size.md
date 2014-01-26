Formats a given filesize in bytes into a human readable filesize
```php
format_size($size)
```
* **size** : the filesize in bytes
* **unit** : the output unit desired
* **decimals** : round to display

> Thanks to JR for is helpful function: http://www.if-not-true-then-false.com/2009/format-bytes-with-php-b-kb-mb-gb-tb-pb-eb-zb-yb-converter/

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