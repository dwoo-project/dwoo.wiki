## Simple modifier plugin
```php
<?php
use Dwoo\Plugin;
class FunctionTest extends Plugin {

	public function process($value) {
		
	}
}
```

## Precompiled modifier plugin
```php
<?php
use Dwoo\Compiler;
use Dwoo\ICompilable;
use Dwoo\Plugin;
class FunctionTest extends Plugin implements ICompilable {

    public static function compile(Compiler $compiler, $value) {

    }
}
```