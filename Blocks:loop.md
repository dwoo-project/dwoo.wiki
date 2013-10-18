Loops over an array of arrays and allows for really simple / small constructs by moving the scope down to each element automatically. It is basically a combination of foreach and with internally.
```php
loop(array $from [, $name = "default ] )
```

> Note that this plugin supports [iterator variables](https://github.com/emulienfou/dwoo2/wiki/Iterator-Variables) through the name parameter and also supports the else plugin.

##Example
###PHP Datas
```php
<?php
array('users' => array(
  array( 'id' => 1, 'name' => 'Bob'),
  array( 'id' => 2, 'name' => 'John' )
)
```
###HTML
```html
{loop $users}
    {$id}-{$name}
{/loop}
```

##Output
```
1-Bob
2-John
```

##Accessing the array key
To access the array key you have to use the `{$_key}` var within the loop, its name is not user-definable to keep this plugin as simple as possible.