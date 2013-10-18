Returns a simple HTML select element filled with a list of all US States.
```php
html_state_select(string $name, [ string $width = "100%", [int $size = false, [bool $multiselect = false]]])
```
* **name** : The name and id of the select element
* **width** : The vertical display size of the select element, defaults to false
* **size** : moo, defaults to foo
* **multiselect** : A flag signifing multiple selections, defaults to false

##Example
```html
{html_state_select name="state" width="200px"}
```

##Output
```
<select name="state" id="state" style="width:200px;">
 <option value="AL">Alabama</option>
 ...
 <option value="WY">Wyoming</option>
</select>
```

##Example
```html
{html_state_select name="state" size="5" multiselect="true"}
```

##Output
```
<select name="state" id="state" style="width:100%;" size="5" multiple="multiple">
 <option value="AL">Alabama</option>
 ...
 <option value="WY">Wyoming</option>
</select>
```