This document describes the syntax and semantics of the template engine and will be most useful as reference to those creating Dwoo templates.

##Synopsis
A template is simply a text file. It can generate any text-based format (HTML, XML, TPL, etc.). It doesn't have a specific extension, .html or .tpl are just fine.

A template contains `variables` or `expressions`, which get replaced with values when the template is evaluated, and `tags`, which control the logic of the template.

Below is a minimal template that illustrates a few basics. We will cover the details later on:
```html
<!DOCTYPE html>
<html>
    <head>
        <title>My Webpage</title>
    </head>
    <body>
        <ul id="navigation">
        {foreach $navigation item}
            <li><a href="{$item.href}">{$item.caption}</a></li>
        {/foreach}
        </ul>

        <h1>My Webpage</h1>
        {$a_variable}
    </body>
</html>
```

In Dwoo there is only one kind of delimiter: `{...}` used `variables`, `expressions` and `tags`.

##IDEs Integration
Seeing that Dwoo use the same syntax as Smarty, you can find many support of syntax highlighting and auto-completion such as :
* Eclipse via the [Smarty Plugin](https://code.google.com/p/smartypdt/)
* PhpStorm (native)
* and more ...

##Variables
The application passes variables to the templates you can mess around in the template. Variables may have attributes or elements on them you can access too. How a variable looks like heavily depends on the application providing those.

You can use a dot (.) to access attributes of a variable (methods or properties of a PHP object, or items of a PHP array), or the so-called "subscript" syntax ([]):
```php
<?php
{$foo}
{$foo.bar}
{$foor['bar']}
```

##Global Variables
The following variables are always available in templates:
* _{$.version}_ : Version number of Dwoo
* _{$.ad}_ : Link to dwoo website
* _{$.now}_ : Request time to execute the page
* _{$.charset}_ : Return the used charset (default: utf-8)

##Functions

##Named Arguments

##Comments

##Including other Templates

##Template Inheritance

##HTML Escaping

##Extensions