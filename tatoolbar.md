This code adds toolbars to textadept, allows to gray and check menu items and adds functions to
compare files and strings (__COMPILING is required__ / download from [releases](https://github.com/gabdub/ta-tweaks/releases)):

Each toolbar can be used in many different ways. The default implementation is as follows:
* #0: The horizontal TOP TOOLBAR is used to show buttons and tabs
* #1: The vertical left toolbar is used to show buttons or LISTS
* #2: The horizontal bottom (external) toolbar is used as a replacement for the STATUS BAR
* #3: The vertical right (external) toolbar is used as a CONFIGURATION panel
* #4: The vertical right (internal) toolbar is used to show the MINIMAP (vertical scroll bar replacement)
* #5: The horizontal bottom (middle) toolbar is used as a RESULTS panel
* #6: The horizontal bottom (internal) toolbar is used as a replacement for the horizontal scroll bar
* #7: Pop-up used to show combobox drop-down lists
* #8: Pop-up used to show dialog boxes
* #9..10: Pop-up toolbars for general use

Only toolbars #0 (top), #2 (status) and #6 (h-scroll) use a horizontal layout to place buttons. The others use a vertical one.

![Toolbars](https://github.com/gabdub/ta-tweaks/wiki/img/tatb.png "Toolbars")

![4 toolbars in action](https://github.com/gabdub/ta-tweaks/wiki/img/tab-win12.png "4 toolbars in action")

Tatoolbar allows to gray and check menu items:

![Menu changes](https://github.com/gabdub/ta-tweaks/wiki/img/ttbmenu.png "Menu changes")


The _toolbar_ object adds the following functions to **textadept** (_current version: 1.2.1 - Mar 21 2022_):

__toolbars__

* toolbar._new(barsize,buttonsize,imgsize,toolbar-num(int) or isvertical(bool),[imgpath],[borderw])_ creates an empty toolbar with square buttons (_toolbar-num_ = 0/false:top, 1/true:vertical, 2:status-bar, 3:config-panel); borderw= optional border width
* toolbar._adjust(bwidth,bheight,xmargin,ymargin,xoff,yoff)_ allows to fine tune some parameters
* toolbar._show(show,[newsize])_ shows/hides the current edited toolbar; newsize= change toolbar width/height

__groups__

* toolbar._seltoolbar(toolbar-num(int) or isvertical(bool), [groupnum], [emptygroup])_ selects which toolbar/group to edit; emptygroup= delete all items inside the group
* toolbar._addgroup(xcontrol,ycontrol,width,height,[hidden])_ adds a buttons group to the current edited toolbar
  (x/y control: 0=allow groups before and after  1=no groups at the left/top  2=no groups at the right/bottom  3=exclusive row/col
  +4=expand  +8=use items size  +16=vert-scroll  +32=show-vscroll)
* toolbar._addtabs(xmargin,xsep,withclose,mod-show,fontsz,fontyoffset,[tab-dragging],[xcontrol],[height],[font-num])_ shows tabs in the current edited toolbar
  (tabs use their own group. xcontrol: 0=allow groups before and after  1=no groups at the left  2=no groups at the right
  3=exclusive row  +4=expand  +8:use items size for width) _font-num_= font family number
* toolbar._showgroup(show)_ shows/hides the current selected group

__buttons__

* toolbar._addbutton(button-name,tooltiptext,[base])_ adds a graphic button to the current edited button-group (icon=button-name). _base_ define where to find the default images in the group or toolbar=toolbar.TTBI-TB.xxx_BASE like CHECK_BASE, RADIO_BASE, etc.
* toolbar._addtext(button-name,text,tooltiptext,W,dropbutton,leftalign,bold,[xoff],[yoff])_ adds a text button or text (button-name="") to the current edited button-group. width: W=0:use text width, >0:fix width.
dropbutton: show a drop down button. xoff/yoff= move the text relative to the default position.
* toolbar._addlabel(text,tooltiptext,W,leftalign,bold,[lblname],[xoff],[yoff])_ adds a text label to the current edited button-group. width: W=0:use text width, >0:fix width.
  "lblname" is only required for changing the label text dinamically. xoff/yoff= move the text relative to the default position.
* toolbar._addspace([space],[hidebar])_ adds some space (separator) to the current edited button-group
* toolbar._gotopos([dx])_ changes next button position: new row/column + dx pixels in the current edited button-group
* toolbar._gotopos(x,y)_ changes next button position to x,y (in pixels) in the current edited button-group
* toolbar._enable(button-name,isenabled,[isgrayed],[onlyinthistoolbar])_ enables/disables a button given its name
* toolbar._selected(button-name,selected,pressed,[onlyinthistoolbar])_ selected:change button-name image (check-boxes); pressed:replace background (pressed buttons).
* toolbar._ensurevisible(button-name,[onlyinthistoolbar])_ ensure that button-name is visible (only if inside an scrollable group)
* toolbar._collapse(name,collapse,[hide height],[onlyinthistoolbar])_ collapse/expand a block of items under this one
* toolbar._seticon(button-name,icon,[nicon],[onlyinthistoolbar])_ sets/changes a button's icon (nicon: toolbar.TTBI-TB.ITxxx or BACKGROUND)
* toolbar._seticon("GROUP"/"TOOLBAR",icon,[nicon],[onlyinthistoolbar])_ sets/changes a group or global toolbar's icon (nicon: toolbar.TTBI-TB.xxx)
* toolbar._setbackcolor(button-name,color,[keep-background-img],[onlyinthistoolbar])_ sets/changes a button's background color
  (-1=transparent, -2=color-picker, -3=chosen color, -4=chosen-red, -5=chosen-green, -6=chosen-blue)
* toolbar._setbackcolor("GROUP"/"TOOLBAR",color,[keep-background-img],[onlyinthistoolbar])_ sets/changes a group's or toolbar's background color (-1=transparent)
* toolbar._setbackcolor("CPICKER",color)_ selects a color in the color picker control
* toolbar._settooltip(button-name,tooltip,[onlyinthistoolbar])_ changes a button's tooltip
* toolbar._settext(button-name,text,[tooltip],[onlyinthistoolbar])_ changes a text button's text (and tooltip)
* toolbar._textfont(fontsize,fontyoffset,NORMcol,GRAYcol,font-num)_ changes the default text buttons font size and colors in the current edited toolbar group. _font-num_= font family number
* toolbar._anchor(name,xright,anchor_end)_ anchor an item to the right of the group. xright= distance from item.xleft to toolbar.xright / 0 = left aligned. anchor_end: anchor item.xright (expand)
* toolbar._setresize(name,h_resize,min-width)_ set the name of the button that resizes the toolbar
* toolbar._setmovepopup(name,t_move)_ set the name of the button that move the popup (dialog caption)

__tabs__

* toolbar._tabfontcolor(NORMcol,HIcol,ACTIVEcol,MODIFcol,GRAYcol)_ changes the default tabs font color in the current edited toolbar
* toolbar._settab(num,tab-text,tooltiptext)_ sets tab _num_ text and tooltip in the current edited toolbar
* toolbar._deletetab(num)_ deletes tab _num_ from the current edited toolbar
* toolbar._activatetab(num)_ activates (selects) tab _num_ in the current edited toolbar
* toolbar._enabletab(num,enabled)_ enables/disables tab _num_ in the current edited toolbar
* toolbar._modifiedtab(num,changed)_ shows/hides change indicator in tab _num_ in the current edited toolbar
* toolbar._hidetab(num,hide)_ shows/hides tab _num_ in the current edited toolbar
* toolbar._tabwidth(num,W,minwidth,maxwidth)_ sets tab _num_ width option: W=0:use text width, >0:fix width, <0:porcent; 0 or minimum; 0 or maximum
* toolbar._tabwidth(num,text)_ sets tab _num_ width using the given text
* toolbar._gototab(pos)_ generates a click in tab _pos_: -1=prev, 1=next, 0=first, 2=last
* toolbar._gettabpos(num)_ return tab _num_ position: 1.. (0:not found) (since 1.2.1)

__get__

* toolbar._getpickcolor()_ returns the selected color in the color picker control (integer in 0xRRGGBB format)
* toolbar._getversion([opt])_ return a string according to opt= 0:ta-toolbar version: "1.1.8 (Dec 14 2020)",
  1: compilation date :"Dec 14 2020", 2:target TA version:"11.0", 3:GTK version: "2.24.32",
  4:number of font families, 100: "" (default font), 101..100+tonumber(toolbar.getversion(4)): font family names,
  5:get pop up last position "x,y"
  6:get "32/64 bits" mode (since 1.2.1)
* toolbar._getflags(name)_ returns an integer with the flags for the current "TOOLBAR", "GROUP" or button-name (see toolbar.TTBF.xxx)
* toolbar._getsize(tbnum)_ return the toolbar height (horizontal tb) or width (vertical tb)

__popup__

* toolbar._popup(ntoolbar, show, x, y, width, height, title)_ shows/hides a popup toolbar in x,y position (default 100,100)
  using a fixed size or adjusted to the controls inside (width=0, height=0) (ntoolbar=7..10)
* toolbar._popup(ntoolbar, show, button-name, button-corner, width, height, title)_ shows/hides a popup toolbar relative to
  _button-name_ position (_button-corner_=xpos+ypos*8, xpos:0..4=left-right, ypos:0..4=top-bottom) using a
  fixed size or adjusted to the controls inside (width=0, height=0) (ntoolbar=7..10).
  _button-name_ can be a tab-number: "T?_TAB#tab-number" ?=toolbar-number (since version: 1.1.13).
  _show_: 0/false= hide popup, 1/true=show popup WITHOUT dialog borders, 2=show popup WITH native dialog borders (since version: 1.1.15),
   +4=keep on when the focus is lost (since version: 1.1.17)
  _title_: dialog title when _show_ = 2 (since version: 1.1.15)

__menuitem__

* toolbar._menustatus(menu_id, status)_ changes a menu item _status_: 0=enabled, 1=checked, 2=unchecked, 3=radio-checked, 4=radio-unchecked, +8=disabled, (+16=radio is group-first)
* _NOTE_: menuitems are created using __ui.menu()__ and set using __ui.menubar__, __ui.context_menu__, __ui.tab_context_menu__ and __ui.toolbar_context_menu__.
  The same ID can be used in several menuitems at the same time. The first letter of a menuitem allows to sets
  its type: TAB (__\t__) = check item, BACKSP (__\b__) = first radio item of a radio group, NEWLINE (__\n__) = radio item of the same radio group.

__update ui__
* toolbar.updatebuffinfo(onoff) des/activates buffer UI updates: window title (buffer filename), status bar
  panels (buffer position, lexer, eol, etc) and toolbar changes (active tab). These changes are saved and posponed
  until _toolbar.updatebuffinfo(true)_ is called. This prevents flickering when updating files in a non active view.

Instead of calling some of this functions directly, it's better to use theming and __require('toolbar')__
(see some examples below)

__filediff__

![filediff](https://github.com/gabdub/ta-tweaks/wiki/img/filediff.png "File diff")


The _filediff_ object adds the following functions:

* filediff._setfile(num, filecontent)_ sets file num (1 or 2) content to compare
* filediff._getdiff(num, dlist)_ returns an int array with the differences:
  * dlist= 1: (line from, line to) lines that are only in file #num (inserted in #num = deleted in the other file)
  * dlist= 2: (line num, other file line num) modified lines (1 line changed in both files)
  * dlist= 3: (line num, count) number of blank lines needed to add under line "num" to align equal lines between files
  * dlist= 4: (nfile, char pos from, len) chars that are only in file1 or file2 (num param is ignored)
    NOTE: char ranges (dlist=2) are generated only for 1 line ranges (this lines are excluded from dlist=1)
* filediff._strdiff(str1,str2)_ returns an int array with (char pos from, len) chars that are only in str1
  (inserted in str1 = deleted in str2)

__minimap__

The _minimap_ object adds the following functions:

* minimap._init(buffnum, linecount, [yszbox] )_ init the minimap: buffer number, buffer line count, change box size in pixels
* minimap._hilight(linenum, color, [exclusive] )_ set line color, exclusive = only if not previously set
* minimap._getclickline()_ returns the last clicked line number
* minimap._scrollpos(linesscreen, firstvisible, color)_ set scroll bar position and size

__tbh_scroll__

The _tbh_scroll_ object adds the following functions:

* tbh_scroll._setmaxcol(maxcol)_ set the horizontal scroll bar maximum column
* tbh_scroll._getclickcol()_ returns the last clicked column number
* tbh_scroll._scrollpos(colsscreen, firstvisible, color)_ set scroll bar position and size

__EVENTS__

* __toolbar_clicked__ (buttonname, ntoolbar, ngroup, keyflags)
  _Left mouse click over button/group/toolbar_
  * buttonname: button name / "TOOLBAR" / "GROUP"
  * since version 1.1.15, when a popup with native dialog borders stops moving, a click event is generated with buttonname = "popup-caption-endmove"
  * ntoolbar= toolbar number
  * ngroup= group number
  * keyflags= toolbar.KEYFLAGS...= SHIFT,CONTROL,ETC (since version: 1.1.14)

* __toolbar_2clicked__ (buttonname, ntoolbar, ngroup, keyflags)
  _Left mouse double click over button/group/toolbar_
  * buttonname: button name / "TOOLBAR" / "GROUP"
  * ntoolbar= toolbar number
  * ngroup= group number
  * keyflags= toolbar.KEYFLAGS...= SHIFT,CONTROL,ETC (since version: 1.1.14)

* __toolbar_Rclicked__ (buttonname, ntoolbar, ngroup, keyflags) return 1 to open "__toolbar_context_menu__".
  _Right mouse click over button/group/toolbar_
  * buttonname: button name / "TOOLBAR" / "GROUP"
  * ntoolbar= toolbar number
  * ngroup= group number
  * keyflags= toolbar.KEYFLAGS...= SHIFT,CONTROL,ETC (since version: 1.1.14)

* __toolbar_tabclicked__ (ntab, ntoolbar, ntabgroup, keyflags)
  _Left mouse click over a tab_
  * ntab= tab number
  * ntoolbar= toolbar number
  * ngroup= tab group number
  * keyflags= toolbar.KEYFLAGS...= SHIFT,CONTROL,ETC (since version: 1.1.14)

* __toolbar_tab2clicked__ (ntab, ntoolbar, ntabgroup, keyflags)
  _Left mouse double click over a tab_
  * ntab= tab number
  * ntoolbar= toolbar number
  * ngroup= tab group number
  * keyflags= toolbar.KEYFLAGS...= SHIFT,CONTROL,ETC (since version: 1.1.14)

* __toolbar_tabRclicked__ (ntab, ntoolbar, ntabgroup, keyflags) return 1 to open "__tab_context_menu__".
  _Right mouse click over a tab_
  * ntab= tab number
  * ntoolbar= toolbar number
  * ngroup= tab group number
  * keyflags= toolbar.KEYFLAGS...= SHIFT,CONTROL,ETC (since version: 1.1.14)

* __toolbar_tabclose__ (ntab, ntoolbar, ntabgroup, keyflags)
  _Tab close button click_
  * ntab= tab number
  * ntoolbar= toolbar number
  * ngroup= tab group number
  * keyflags= toolbar.KEYFLAGS...= SHIFT,CONTROL,ETC (since version: 1.1.14)

* __toolbar_tabdragged__ (ntab, ntoolbar, ntabgroup, keyflags)
  _The tab 'ntab' was dragged_ (since version: 1.2.1)
  * ntab= tab number
  * ntoolbar= toolbar number
  * ngroup= tab group number
  * keyflags= 0

* __popup_close__ (npop)
  _Close pop-up toolbar_
  * npop= pop-up toolbar number (toolbar.FIRST_POPUP .. toolbar.NTOOLBARS)

* __popup_key__ (npop, keycode, keyflags) return 1 to ignore default key action.
  _Key pressed in pop-up_
  * npop= pop-up toolbar number (toolbar.FIRST_POPUP .. toolbar.NTOOLBARS)
  * keycode= toolbar.KEY.keyname (keycode == toolbar.KEY.ESCAPE default action= fire "popup_close" event)
  * keyflags= toolbar.KEYFLAGS...= SHIFT,CONTROL,ETC (since version: 1.1.14)

* __popup_focus__ (npop, focused)
  _Pop-up focus changed. Emited only for popups shown with 'show' param +4 (since version: 1.1.17)_
  * npop= pop-up toolbar number (toolbar.FIRST_POPUP .. toolbar.NTOOLBARS)
  * focused= 0 (focus lost), 1 (focus gained)

* __minimap_scroll__ (dir)
  _Mouse wheel over minimap_
  * dir= +1 / -1 (scroll direction)

* __tbh_scroll__ (dir)
  _Mouse wheel over horizontal scroll bar_
  * dir= +1 /-1 (scroll direction)

__CONSTANTS__

see [constants.lua](https://github.com/gabdub/ta-tweaks/tree/master/modules/toolbar/constants.lua)


***

__How to install:__

* __Tatoolbar__ can be compiled or downloaded from [releases](https://github.com/gabdub/ta-tweaks/releases)
* __Compiling:__
 * Consult the Textadept documentation on how to compile: https://orbitalquark.github.io/textadept/manual.html#compiling
 * Make sure that all the required packages are installed, all the dependencies are satisfied (__make deps__) and that TA compiles without errors (__make__)
 * Rename Textadept __executable__ and /src/__textadept.c__ to backup them
 * Copy tatoolbar/src content (*.c and *.h) into Textadept/src folder
 * Go to Textadept/src folder and run __touch *.c__ to force recompiling all the C files
 * Compile TA again (__make__)

* Backup your __~/.textadept/init.lua__
* Copy __init.lua__ and __toolbar_config__ files into __~/.textadept/__
* Copy __lexers__, __modules__, __themes__ and __toolbar__ folders into __~/.textadept/__

_Notes_:

* I try to keep textadept.c file up to date (the target TA version is set in: __#define TA_VERSION__)
so you can just overwrite it before compiling. If you want to compile a different version, you can edit the current Textadept/src/textadept.c file
and add the lines shown in src/textadept.c that contains the text "USE_TA_TOOLBAR".
* Since version 1.2.1, __Makefile__ is no longer modified (textadept.c includes all other *.c files) and Tatoolbar is compatible with GTK3 and GTK2.
Older versions (1.1.x) only support GTK2.


__Optional steps:__

* Comment the modules you don't want to use in init.lua
* Add your own customizations


***


__Basic use:__

* Use the configured panels
```
if toolbar then
  require('toolbar')
  require('htmltoolbar')

  --set the configured theme
  toolbar.set_theme_from_config()

  --change some theme defaults here
  --toolbar.back[2]="ttb-back2-down"

  --create the configured toolbars
  toolbar.create_from_config()

  --add some buttons
  toolbar.addaction("save")
  ...

  if minimap then toolbar.minimap_setup() end
  toolbar.ready()
end
```

* Or create the toolbars manually:
```
if toolbar then
  function toolbar.cmd(name,func,tooltip,icon)
    toolbar.addbutton(name,tooltip)
    toolbar[name]= func
    if icon then
      toolbar.seticon(name,icon)
    end
  end
  function toolbar.textcmd(text,func,tooltip)
    toolbar.addtext(text,text,tooltip)
    toolbar[text]= func
  end
  events.connect("toolbar_clicked", function(button)
    if toolbar[button] ~= nil then
      toolbar[button]()
    else
      ui.statusbar_text= button.." clicked"
    end
  end)

  --create toolbar: barsize= 27 pix, buttonsize= 24x24 pix, imgsize= 16x16 pix
  toolbar.new(27, 24, 16)
  --add buttons here
  toolbar.show(true)
end
```

* Add some buttons using __actions__:

```
  toolbar.addaction("save")
  toolbar.addaction("saveas")
```

* or without __actions__:

```
  toolbar.cmd("document-new", buffer.new,      "New [Ctrl+N]") --icon equals name, get from images path
  toolbar.cmd("save",         io.save_file,    "Save [Ctrl+S]", "document-save") --diferent icon name, get from images path
  toolbar.cmd("save-as",      io.save_file_as, "Save as [Ctrl+Shift+S]", "C:\\textadept\\textadept_NIGHTLY9\\core\\images\\bar-dark\\document-save-as.png")) --full path to the icon file
  toolbar.addtext("", "Buttons:","") --pasive text
  toolbar.textcmd("reload",   io.reload_file,  "Reload buffer") --text button
```

NOTE: the icon images __must be PNG__ files. If only the icon name is given, the toolbar uses the images path given in the toolbar.new() 5th parameter (or "Textadept/core/images/bar" if not) and adds the name and the ".png" extension.

* Add some separators:

```
  toolbar.seticon("TOOLBAR","myseparator",4) --optionally change the default separator image
  toolbar.addspace() --add a half button separator with a vertical line in between
  toolbar.addspace(30) --set separator size
  toolbar.addspace(0,true) --don't show an image in the middle
```

* Add code to enable/disable your buttons:

```
  if toolbar then
    toolbar.enable("go-previous", (jump_list.pos >= 1) )
    toolbar.enable("go-next", (jump_list.pos < #jump_list))
  end
```

* one row is not enought?

```
  toolbar.new(54, 24, 16) --create a bar with room for two rows
  toolbar.seticon("TOOLBAR", "ttb-back") --optinally add a background image (27 pix high) to draw lines at the end of every row
  --define row #1 buttons
  toolbar.gotopos(3); --new row plus 3 pixels (since each rows is 27 pix and the buttons are 24 pix)
  --define row #2 buttons
```

__Some examples:__

**Vertical toolbar**

![vertical toolbar](https://github.com/gabdub/ta-tweaks/wiki/img/vertical.png "Vertical toolbar")

**Horizontal toolbar**

![horizontal toolbar](https://github.com/gabdub/ta-tweaks/wiki/img/horizontal.png "Horizontal toolbar, other theme")

**Dual row toolbar**

![dual row toolbar](https://github.com/gabdub/ta-tweaks/wiki/img/horizontalx2.png "Horizontal toolbar, two rows")


see also:
* [configuration panel](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---configuration-panel)
* [status bar](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---status-bar)
* [tabs & theming](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---tabs-&-theming)
* [left panel](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---left-panel)
* [results panel](https://github.com/gabdub/ta-tweaks/wiki/tatoolbar---results-panel)

see [tatoolbar code](https://github.com/gabdub/ta-tweaks/tree/master/tatoolbar/src)