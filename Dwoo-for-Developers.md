This chapter describes the API to Dwoo and not the template language. It will be most useful as reference to those implementing the template interface to the application and not those who are creating Dwoo templates.

##Basics

```php
<?php
// Include the main class and register autoloader class (it should handle the rest on its own)
require 'lib/Dwoo/Autoloader.php';
Dwoo\Autoloader::register();

// Create a Dwoo core object
$dwoo = new Dwoo\Core();

// Create some data
$data = array('a'=>5, 'b'=>6);

// Output the result ... 
$dwoo->output('path/to/index.tpl', $data);
// ... or get it to use it somewhere else
echo $dwoo->get('path/to/index.tpl', $data);
```

##File & Data objects

##Compiler object