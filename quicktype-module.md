this module adds the following bindings:

* __ALT+1 ALT+2 ALT+3 ALT+4 ALT+5 ALT+0__: type some C snippets that I frequently use
* __ALT+6__: convert the selected text from hex to ascii ('536F6674' or '53 6F 66 74' or '53,6F,66,74' => 'Soft') and optionally copy the result to the clipboard
* __ALT+&__: generate/verify S19 checksum from the selected text ('536F6674' or 'S1536F6674' => '63'; verify 'S1536F667463' => '00'=OK) and optionally copy the result to the clipboard
* __ALT+7__: code block comment (always in column 1, don't use / * .. * /, check all lines before uncommenting)
* __ALT+8__: sort current buffer
* __ALT+9__: multiline typer = type some text at the beginning / end of each text line
* __ALT+)__: select rectangular column down
* __CONTROL+, CONTROL+.__: Goto previous/next lua function/C-block begin
* __CONTROL+; CONTROL+:__: Goto previous/next lua function end/C-block end

__Usage:__

Copy _quicktype_ module into __~/.textadept/modules__ and add the following to your personal _init.lua_ file:
```lua
require('util')
require('quicktype')
```

see [quicktype code](https://github.com/gabdub/ta-tweaks/tree/master/modules/quicktype)