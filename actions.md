this module replace the standard __textadept/keys.lua__ and __textadept/menu.lua__ modules.

__Features:__

* unify function calling from menus, keyboard accelerators and toolbar buttons
* control the state of menus and toolbar buttons: checked, radio-checked and disabled
* can be macro recorded, played and saved
* allow to change toolbar buttons text and icon dynamically

__Usage:__

Copy _modules/textadept_ folder into __~/.textadept/modules__.

Some usage examples:
```lua
  --add toolbar buttons
  toolbar.addaction("prev_position")
  toolbar.addaction("next_position")
  toolbar.addspace()
  toolbar.addaction("new")
```

```lua
  --menu definition
  actions.menubar = {
  {
    title = _L['_File'],
    {"new","open","recent","reload","save","saveas","saveall",SEPARATOR,
     "close","closeall",SEPARATOR,
     "session_load","session_save",SEPARATOR,
     "quit"}
  },
  --...
```
  
Some action creation examples:
```lua
  --add a new action: name + menu text + command + accelerator + dynamic icon + always enabled + dynamic button text
  local function mrec_toggle()
    if actions.recording then mrec_stop() else mrec_start() end
  end
  local function mrectog_icon()
    return (actions.recording and "media-playback-stop" or "media-record")
  end
  local function mrectog_text()
    return (actions.recording and "Stop macro recording" or "Start macro recording")
  end
  actions.add("toggle_macrorec", '_Start/stop macro recording', mrec_toggle, "cf7", mrectog_icon, nil, mrectog_text)
```

```lua
  --add a new action: name + menu text + command + NO accelerator + fixed icon + enable control + button text = menu text
  local function mrecstop_status()
    return (actions.recording and 0 or 8) --8=disabled
  end
  actions.add("stop_macrorec", '_Stop macro recording', mrec_stop, nil, "media-playback-stop", mrecstop_status)
```
