Using Template and Data objects:
```php
<?php
// Register Dwoo Autoloader
require 'lib/Dwoo/Autoloader.php';
Dwoo\Autoloader::register();

// Call Dwoo core
$dwoo = new Dwoo\Core();

// Load a template file, this is reusable if you want to render multiple times the same template with different data
$tpl = new Dwoo\Template\File('path/to/index.tpl');

// Create a data set, this data set can be reused to render multiple templates if it contains enough data to fill them all
$data = new Dwoo\Data();
// Fill it with some data 
$data->assign('foo', 'BAR'); 
$data->assign('bar', 'BAZ'); 
 
// Output the result ... 
$dwoo->output($tpl, $data); 
// ... or get it to use it somewhere else 
$dwoo->get($tpl, $data);
```