## Simple block plugins
```php
<?php
use Dwoo\Block\Plugin;
class BlockTest extends Plugin { 
    // parameters go here if you need any settings
    public function init() { 
    } 
 
    // this can be ommitted, it's called once when the block ends, don't implement if you don't need it
    public function end() { 
    } 
 
    // this is called when the block is required to output it's data, it should read $this->buffer, process it and return it
    public function process() {
    } 
}
```

## Precompiled block plugins
```php
<?php
use Dwoo\Block\Plugin;
use Dwoo\Compiler;
use Dwoo\ICompilable\Block;
class BlockTest extends Plugin implements Block {

    public function init() {
    }
 
    public static function preProcessing(Compiler $compiler, array $params, $prepend, $append, $type) { 
        return Compiler::PHP_OPEN.$prepend.' ob_start(); '.$append . Compiler::PHP_CLOSE; 
    } 
 
    public static function postProcessing(Compiler $compiler, array $params, $prepend, $append, $content) {
        // the block is responsible for outputting it's entire content (passed as $content), 
        // so you can transform it and then return it, but in this case we don't because 
        // we want the content to be uppercased at runtime and not at compile time
        return $content . Compiler::PHP_OPEN.$prepend.' $tmp = ob_get_clean(); echo strtoupper($tmp); '.$append . Compiler::PHP_CLOSE; 
    } 
}
```