this module adds the following bindings:

* __CTRL+TAB__: goto next buffer using a MRU list
* __CTRL+SHIFT+TAB__: goto previous buffer

__Features:__

* Textadept version 8 and 9 compatible
* Implements a more standard way to handle CTRL+TAB and CTRL+SHIFT+TAB
* It travels the buffers in Most Recent Use order
* Allows to choose any file by holding the control key down and pressing the TAB or shift+TAB keys several times before releasing the control key
* Ignores project file and search results (_project.lua_)

__Usage:__

Copy _ctrl_tab_mru_ module into __~/.textadept/modules__ and add the following to your personal _init.lua_ file:
```lua
require('util')
require('ctrl_tab_mru')
```

see [ctrl_tab_mru code](https://github.com/gabdub/ta-tweaks/tree/master/modules/ctrl_tab_mru)
