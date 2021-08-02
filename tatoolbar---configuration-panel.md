The configuration panel allows you to configure options in groups organized in tabs. It's the easiest way to use __tatoolbar__.

![config panel 1](https://github.com/gabdub/ta-tweaks/wiki/img/tab-win13.png "config panel 1")

![config panel 2](https://github.com/gabdub/ta-tweaks/wiki/img/tab-win14.png "config panel 2")

![font config panel](https://github.com/gabdub/ta-tweaks/wiki/img/font_config.png "font config panel")

The configuration settings are kept in __~/.textadept/toolbar_config__.

You can add more panels and choose which options to save (comments are added automatically). For example:
```
;===[ Toolbar ]===
;THEME
cbo.theme:bar-sm-light
;TABS
;Tabs position
tbtabs:2
;Show close button
tbtabclose:1
;Close with double click
tbtab2clickclose:2
;STATUS BAR
tbshowstatbar:true
;VERTICAL BAR
tblist_hideprj:true
;MINI MAP
tbshowminimap:true
tbhidemmapcfg:true
tbreplvscroll:true
tbreplhscroll:false
;===[ Color ]===
;Editor
color.text_fore:0x101000
color.text_back:0xd6e7ff
color.caret:0x362b00
......
;Diff Lexer
color.yellow:0x7FFFFF
color.red:0x9999FF
color.green:0x7AE584
;TYPER
;Order
ctypeorder:1
;Format
ctypeformat:1
;IMPORT
;===[ Fonts ]===
;Editor
cbo.fontsize_editor:default size
font.editor:(default)
;Toolbars
cbo.fontsize_toolbars:default size
font.toolbars:(default)
;Tabs
cbo.fontsize_tabs:default size
font.tabs:(default)
;Status bar
cbo.fontsize_status:default size
font.status:(default)
;===========
LEXER:INDENT
lua:s2
asm:s2
cpp:s2
mas:s4
ansi_c:s2
text:s2
```

The panel simplifies the creation of the toolbar because almost all the options are set from the "Toolbar" tab:
```
if toolbar then
  require('toolbar')
  require('htmltoolbar')

  toolbar.set_theme_from_config() --set the configured theme

  --change theme defaults here
  --toolbar.back[2]="ttb-back2-same"
  --toolbar.back[2]="ttb-back2-down"

  toolbar.create_from_config()  --create the configured toolbars

  --add some buttons
  if Proj then
    toolbar.cmd("tog-projview", Proj.toggle_projview,"Hide project [Shift+F4]", "ttb-proj-o")
    toolbar.addspace(4,true)
    toolbar.cmd("go-previous",  Proj.goto_prev_pos,  "Previous position [Shift+F11]")
    toolbar.cmd("go-next",      Proj.goto_next_pos,  "Next position [Shift+F12]")
    Proj.update_go_toolbar()
    toolbar.addspace()
    toolbar.cmd("document-new", Proj.new_file,   "New [Ctrl+N]")
  end

  toolbar.cmd("document-save",    io.save_file,    "Save [Ctrl+S]")
  toolbar.cmd("document-save-as", io.save_file_as, "Save as [Ctrl+Shift+S]")
  toolbar.addspace()
  toolbar.cmd("tog-book", textadept.bookmarks.toggle, "Toggle bookmark [Ctrl+F2]", "gnome-app-install-star" )

  if Proj then toolbar.cmd("trimsp", Proj.trim_trailing_spaces, "Trim trailing spaces","dialog-ok")  end

  toolbar.ready() --toolbars ready, show them
end
```

Color properties are saved in **~/.textadept/themes/colors.lua** and can be loaded inside the theme file using:
```
--COLORS--
dofile(_USERHOME..'/themes/colors.lua')
```
see files: ggg.lua and colors.lua in [theme folder](https://github.com/gabdub/ta-tweaks/tree/master/themes)

see also:
* [tatoolbar](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar)
* [status bar](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---status-bar)
* [tabs & theming](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---tabs-&-theming)
* [left panel](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---left-panel)
* [results panel](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---results-panel)

see [toolbar code](https://github.com/gabdub/ta-tweaks/tree/master/modules/toolbar)