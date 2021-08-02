__Left toolbar:__

There are currently 3 options for the left vertical toolbar that can be enabled using __'require'__ in _init.lua_.

* User buttons
* HTML toolbar
* LIST toolbar

**User buttons**

![User buttons](https://github.com/gabdub/ta-tweaks/wiki/img/left_tb_1.png "User buttons")

This is the default option (no 'require' is needed). It can be shown/hide from the configuration panel.
Just add the buttons you like as shown in the picture.


**HTML toolbar**

![HTML toolbar](https://github.com/gabdub/ta-tweaks/wiki/img/left_tb_2.png "HTML toolbar")

This toolbar allows you to type some common html tags. Some modifiers can be turned on/off by pressing the
buttons named: "cl" (to add "class="), "id" (to add "id=") or "st" (to add "style=").
It is automatically displayed in buffers that use the 'html' lexer and can be manually shown/hide from
the View menu (_Shift+F10_) or from the configuration panel.
Add __require('htmltoolbar')__ to init.lua to activate.


**LIST toolbar**

![LIST toolbar](https://github.com/gabdub/ta-tweaks/wiki/img/left_tb_3.png "LIST toolbar")

This toolbar allows you to install different types of lists.
_Control+F6_ (or from the configuration panel): show/hide the left panel
_F6_/_Shift+F6_: change to next/previous list

Add __require('listtoolbar')__ to init.lua to activate and __require('listtoolbar.xxx')__ to add the desired lists:

* __require('listtoolbar.recentprojlist')__ recent projects list

* __require('listtoolbar.projlist')__ project list

* __require('listtoolbar.ctaglist')__ ctag list: view and jump to the symbols defined in the current buffer.
It requires the project module and an open project with a ctag file defined. _Alt+F6_: filter ctag list

* __require('listtoolbar.filebrowser')__ basic file browser

see also:
* [tatoolbar](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar)
* [configuration panel](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---configuration-panel)
* [status bar](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---status-bar)
* [tabs & theming](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---tabs-&-theming)
* [results panel](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---results-panel)

see code:
* [htmltoolbar](https://github.com/gabdub/ta-tweaks/tree/master/modules/htmltoolbar)
* [listtoolbar](https://github.com/gabdub/ta-tweaks/tree/master/modules/listtoolbar)
