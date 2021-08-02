__Results panel:__

This toolbar allows you to install different types of lists.
_Control+F10_ (or from the configuration panel): show/hide the results panel
_F10_/_Shift+F10_: change to next/previous list

Add __require('results')__ to init.lua to activate and __require('results.xxx')__ to add the desired lists:

* __require('results.printresults')__ Console output

* __require('results.searchresults')__ Search results


**Console output**

![Console output](https://github.com/gabdub/ta-tweaks/wiki/img/console_out.png "Console output")

The output of **ui.print()** is redirected to this panel.
Console commands are marked with icons to visually group the command with its responses.
Lines with lua errors are also marked (double click jumps to error line).

**Search results**

![Search results](https://github.com/gabdub/ta-tweaks/wiki/img/search_results.png "Search results")

The search results and the file comparison summary are displayed in this panel.


see also:
* [tatoolbar](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar)
* [configuration panel](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---configuration-panel)
* [status bar](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---status-bar)
* [tabs & theming](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---tabs-&-theming)
* [left panel](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---left-panel)

see code:
* [results](https://github.com/gabdub/ta-tweaks/tree/master/modules/results)
