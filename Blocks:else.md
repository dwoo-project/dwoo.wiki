Generic else block, it supports all builtin optional-display blocks which are [if](https://github.com/emulienfou/dwoo2/wiki/Blocks:if), [loop](https://github.com/emulienfou/dwoo2/wiki/Blocks:loop), [for](https://github.com/emulienfou/dwoo2/wiki/Blocks:for), [foreach](https://github.com/emulienfou/dwoo2/wiki/Blocks:foreach) and [with](https://github.com/emulienfou/dwoo2/wiki/Blocks:with).


If any of those block contains an else statement, the content between `{else}` and `{/*blockname*}` (you do not need to close the else block) will be shown if the block's condition has no been met.

##Example
```html
{foreach $array val}
  $array is not empty so we display it's values : {$val}
{else}
  if this shows, it means that $array is empty or doesn't exist.
{/foreach}
```
