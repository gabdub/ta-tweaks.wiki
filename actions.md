this module replace the standard __textadept/keys.lua__ and __textadept/menu.lua__ modules.

__Features:__

* unify function calling from menus, keyboard accelerators and toolbar buttons
* control the state of menus and toolbar buttons: checked, radio-checked and disabled
* can be macro recorded, played and saved
* allow to change toolbar buttons text and icon dynamically

__Usage:__

Copy _modules/textadept_ folder into __~/.textadept/modules__.

Some usage examples:


__add toolbar buttons using actions__
```lua
toolbar.addaction("prev_position")
toolbar.addaction("next_position")
toolbar.addspace()
toolbar.addaction("new")
```

__menu definition using actions__
```lua
actions.menubar = {
{
  title = _L['_File'],
  {"new", "open", "recent", "reload", "save", "saveas", "saveall", SEPARATOR,
   "close", "closeall", SEPARATOR, "session_load", "session_save", SEPARATOR, "quit"}
},
...
--right-click context menu
actions.context_menu = {
  {"undo", "redo", SEPARATOR, "cut", "copy", "paste", "delete_char", SEPARATOR, "selectall"}
}
--tabbar context menu
actions.tab_context_menu = {
  {"close", SEPARATOR, "save", "saveas", SEPARATOR, "reload"}
}
```

Some creation examples:

__name + menu/button text + command__
```lua
actions.add("export_tohtml", 'Export to _HTML...', M.to_html)
```

__name + menu/button text + command + accelerator__
```lua
actions.add("dump_cmds", "Dump commands", function() actions.select_command(true) end, "ctrl+f5")
```

__name + menu/button text + command + fixed icon + enable-control__
```lua
local function mrecstop_status()
  return (actions.recording and 0 or 8) --8=disabled
end
actions.add("stop_macrorec", '_Stop macro recording', mrec_stop, nil, "media-playback-stop", mrecstop_status)
```

__name + menu text + command + accelerator + dynamic icon + dynamic button text__
```lua
local function mrec_toggle()
  if actions.recording then mrec_stop() else mrec_start() end
end
local function mrectog_icon()
  return (actions.recording and "media-playback-stop" or "media-record")
end
local function mrectog_text()
  return (actions.recording and "Stop macro recording" or "Start macro recording")
end
actions.add("toggle_macrorec", '_Start/stop macro recording', mrec_toggle, "ctrl+f7", mrectog_icon, nil, mrectog_text)
```

__name + menu text + command + accelerator + dynamic icon + CHECK-BOX + dynamic button text__
```lua
local function tcv_status()
  return (toolbar.config_toolbar_shown and 1 or 2) --check
end
local function tcv_icon()
  if toolbar.config_toolbar_shown then
    return "ttb-proj-c"
  end
  return "visualization"
end
local function tcv_text()
  if toolbar.config_toolbar_shown then
    return "Hide configuration panel"
  end
  return "Show configuration panel"
end
actions.add("toggle_viewcfgpanel", 'Sh_ow Config panel', toolbar.toggle_showconfig, "ctrl+f9", tcv_icon, tcv_status, tcv_text)
```
![action in action](https://github.com/gabdub/ta-tweaks/wiki/img/action.png "Action in action")

__State update__

When an action state changes, __actions.updateaction()__ must be called to reflect the new state in menus and toolbars. For example:

```lua
function Proj.goprev_status() --go prev position
  return ((jump_list.pos >= 1) and 0 or 8) --8=disabled
end
function Proj.gonext_status() --go next position
  return ((jump_list.pos < #jump_list) and 0 or 8) --8=disabled
end
function Proj.update_go_toolbar()
  actions.updateaction("prev_position")
  actions.updateaction("next_position")
end
```

__Select command (Ctrl+Shift+E)__

All defined actions are listed in the "Run command" dialog that is shown when the "Select command" is run.

![action list](https://github.com/gabdub/ta-tweaks/wiki/img/actionlist.png "Action list")

__macro recording using actions__

* All run actions can be recorded, played back and saved to a file for later use
* Typed text is encoded like an action that starts with "!" (this text will be "inserted" when played back)
* The "Select command" can be used as an action choser when recording macros (the "Select command" action is not recorded but the choosen action it is)
* If an action call another, only the first (top level action) is recorded

![macro recording in action](https://github.com/gabdub/ta-tweaks/wiki/img/macrorec.gif "Macro recording in action")

__Actions compatibility__

This example shows how to change the [Export](https://github.com/orbitalquark/textadept-export) module to be compatible with actions in an "optional" way.

```lua
if actions then
  --USING ACTIONS--
  actions.add("export_tohtml", 'Export to _HTML...', M.to_html)
  local m_file= actions.getmenu_fromtitle(_L['_File'])
  local mit= m_file[1]
  table.insert(mit, #mit - 1, "") -- separator
  table.insert(mit, #mit - 1, "export_tohtml")
else
  --ORIGINAL CODE--
  local m_file = textadept.menu.menubar[_L['_File']]
  table.insert(m_file, #m_file - 1, {''}) -- separator
  table.insert(m_file, #m_file - 1, {
    title = 'E_xport',
    {'Export to _HTML...', M.to_html}
  })
end
```

see [actions code](https://github.com/gabdub/ta-tweaks/tree/master/modules/textadept)
