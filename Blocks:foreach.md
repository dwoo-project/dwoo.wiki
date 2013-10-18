Similar to the php foreach block, loops over an array
```php
foreach(array $from, [ string $key = null, [ string $item = null, [ string $name = 'default', [ string $implode = null ]]]])
```
* **from** : the array that you want to iterate over
* **key** : variable name for the key (or for the item if item is not defined)
* **item** : variable name for each item
* **name** : foreach name to access it's iterator variables
* **implode** : if provided, this will be added between every item

> Note that this plugin supports [iterator variables](https://github.com/emulienfou/dwoo2/wiki/Iterator-Variables) through the name parameter and also supports the [else](https://github.com/emulienfou/dwoo2/wiki/Blocks:else) plugin.

##Example
###PHP datas
```php
<?php
array(
  'arr' => array(
    array('id'=>1, 'name'=>'Jim'),
    array('id'=>2, 'name'=>'John'),
    array('id'=>3, 'name'=>'Bob'),
  )
)
```
###HTML
```html
{foreach $arr val implode=", "}
  {$val.id} - {$val.name}
{/foreach}
```

##Output
```
1 - Jim,
2 - John,
3 - Bob
```

> The implode parameter allows you to use a comma or whatever you want to use to separate your items in a much easier way than having to do `{if $.foreach.name.last}`, `{/if}` inside the foreach block for example.