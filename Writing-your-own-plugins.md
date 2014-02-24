Dwoo plugins come in different flavours, **functions/modifiers**, **blocks/tags** and **filters**. All of those need to be build with classes.

Before we start, you should know about those general plugin features :
* Dwoo automatically loads the plugins that are in it's **Plugins** directory, along with those you manually add through `\Dwoo\Loader::addDirectory`.
However, for those plugins to work correctly, they must follow some naming conventions. The function plugins must be declared as `Function<name>`, block plugins must be declared as `Block<name>` while the filters use `Filter<name>` and processors use `Processor<name>`. Plugins added manually must follow those rules when using `\Dwoo\Loader::addDirectory` method.

* The parameter names that you define in your plugin and the default values as well are important, because that will define the parameter names to use in the template when you call that plugin, and it will also allow the compiler to detect when a required argument is missing, so that plugins don't have to handle that logic.

* The main functions for each plugin, the ones that accept the parameters, can have a rest array parameters, which aggregates all unmapped parameters. It has to be declared as `array $rest` or `array $rest=array()` to work as it should. See the [array](https://github.com/emulienfou/dwoo/wiki/Helpers:array) and [math](https://github.com/emulienfou/dwoo/wiki/Functions:math) plugins for examples.