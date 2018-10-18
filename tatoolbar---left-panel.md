__Left toolbar:__

There are currently 3 options for the left vertical toolbar that can be enabled using __'requiere'__ in _init.lua_.

* User buttons
* HTML toolbar
* LIST toolbar

**User buttons**

![User buttons](https://github.com/gabdub/ta-tweaks/wiki/img/left_tb_1.png "User buttons")

This is the default option (no 'requiere' is needed). It can be shown/hide from the configuration panel.
Just add the buttons you like as shown in the picture.


**HTML toolbar**

![HTML toolbar](https://github.com/gabdub/ta-tweaks/wiki/img/left_tb_2.png "HTML toolbar")

This toolbar allows to type some common html tags. Some modifiers can be turned on/off by pressing the
buttons named: "cl" (to add "class="), "id" (to add "id=") or "st" (to add "style=").
It is shown automaticaly in buffers that use the 'html' lexer and can be manually shown/hide from
the View menu (_Shift+F10_) or from the configuration panel.
Add __requiere('htmltoolbar')__ to init.lua to activate.


**LIST toolbar**

![LIST toolbar](https://github.com/gabdub/ta-tweaks/wiki/img/left_tb_3.png "LIST toolbar")

This toolbar allows to view and jump to symbols defined in the selected buffer.
It requieres the project module and an open project with a ctag file defined.
It can be manually shown/hide from the View menu (_Shift+F10_) or from the configuration panel.
Add __requiere('listtoolbar')__ to init.lua to activate.


see also:
* [tatoolbar](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar)
* [status bar](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---status-bar)
* [tabs & theming](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---tabs-&-theming)

see code:
[htmltoolbar code](https://github.com/gabdub/ta-tweaks/tree/master/modules/htmltoolbar)
[listtoolbar code](https://github.com/gabdub/ta-tweaks/tree/master/modules/listtoolbar)
