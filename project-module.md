__Features:__

* Allow to group files in projects
* Use a simple text format. See [proj_data.lua](https://github.com/gabdub/ta-tweaks/tree/master/modules/project/proj_data.lua)
* The project can be shown using a buffer or a toolbar panel (__requieres compiling__ and set _USE_LISTS_PANEL= true_)
  * In buffer mode: One view is used to show the project files as a vertical list (read only)
  * In panel mode:  The project files are shown in a vertical panel
* Double click opens the file
* The current file is hilited in the tree
* Main and context submenus
* F4 enter/exit project edit mode
* Search in project files results can be shown using a buffer or a toolbar panel (__requieres compiling__ and set USE_RESULTS_PANEL= true_)
  * In buffer mode: the results are shown in another view with hilite (read only)
  * In panel mode:  the results are shown in an horizontal panel
* Recent project list
* Menus to create new projects and add files to the project (the current file, all open files or all files from a directory)
* CTAG file search (add a text file to the project and mark it as a CTAG file) (use the RUN command to update the file)
* RUN commands from the project (add a command to the project an run it with a double click or enter)
* RUN command parameter __%{projfiles}__ is replaced with a temporary filename that includes the list of all project files
* RUN command parameter __%{projfiles.ext1.ext2...}__ only project files with the given extensions are included
* Select more than one file or command to open/run several at once (only in buffer mode)
* Edit menu: Trim trailing spaces
* SVN and GIT: multiple repositories per project
* SVN and GIT: compare file to HEAD
* SVN and GIT: get basic file info ("svn info" / "git show")


this module adds the following bindings:

* __F4__: _(in project view)_ Toggle project file mode (edit / select)
* __F4__: _(in a regular file)_ Go to project view
* __SHIFT+F4__: Show/Hide project view
* __F5__: _(in project view)_ Refresh syntax highlighting + project folding
* __F6__: _(in a regular file)_ Compare current file to SVN/GIT HEAD (on / off)
* __F8__: _(in a regular file)_ Compare the file in the left panel with the file in the right panel (on / off)
* __CTRL+H__: _(in project view)_ Show the complete path of the file in the selected row
* __CTRL+SHIFT+O__: Snapopen project files
* __ALT+O__: Open a file using the selected text or the text under the cursor or change buffer extension {c,cpp} <--> {h,hpp} or ask
* __F11__: Search for a word in the project CTAG file (save current position)
* __SHIFT+F11__: Navigate to previous position
* __SHIFT+F12__: Navigate to next position
* __CONTROL+F11__: Store current position
* __CONTROL+F12__: Clear all positions
* __SHIFT+ALT+F__: Search for text in all project files
* __ESC__: Close search view, then, moves between project and files view
* __CONTROL+PgUp__: Previous buffer
* __CONTROL+PgDn__: Next buffer

__Usage:__

Copy _project_ module into __~/.textadept/modules__ and the folders _themes_ and _lexers_ into __~/.textadept/__
and add the following to your personal _init.lua_ file (or use the provided _init.lua_ file as an example):
```lua
require('util')
require('project')
```

**SELECT Mode**

![select mode](https://github.com/gabdub/ta-tweaks/blob/master/screencapt/ta_proj_sel.png "Project in select mode")

**EDIT Mode**

![edit mode](https://github.com/gabdub/ta-tweaks/blob/master/screencapt/ta_proj_edit.png "Project in edit mode")

**Project File Search**

![file search](https://github.com/gabdub/ta-tweaks/blob/master/screencapt/ta_search.png "Search text in Project files")


see [project code](https://github.com/gabdub/ta-tweaks/tree/master/modules/project)