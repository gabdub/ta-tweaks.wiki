(based on http://foicica.com/wiki/goto-nearest-occurrence) this module adds the following bindings:

* __F3__ goto nearest occurrence FORWARD
* __CTRL+F3__: goto nearest occurrence BACKWARD
* __ALT+F3__: goto nearest occurrence CHOOSE SEARCH OPTIONS
* __SHIFT+F3__: ASK + goto nearest occurrence FORWARD
* __CTRL+SHIFT+F3__: goto nearest occurrence TOGGLE SEARCH OPTIONS (soft <-> strict)
* __SHIFT+ALT+F__: Search for text in all project files (requires project.lua)

__Features:__

* Textadept version 8 and 9 compatible
* Quick search of the selected text (if not text is selected, repeat last search)
* All the buffers use the same 'last searched text' and search options
* Based on Ultra-Edit editor F3 search key
* Four search options:
  * 'Word:no + Ignore case (soft match)'
  * 'Word:no + Match case'
  * 'Word:yes + Ignore case'
  * 'Word:yes + Match case (strict match)'

__Usage:__

Copy _goto_nearest_ module into __~/.textadept/modules__ and add the following to your personal _init.lua_ file:
```lua
require('util')
require('goto_nearest')
```
_Optional:_
```lua
--replace CTRL+F with SHIFT+F3
keys.cf =  keys.sf3
```

see [goto_nearest code](https://github.com/gabdub/ta-tweaks/tree/master/modules/goto_nearest)
