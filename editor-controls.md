Before you start messing with the in-game editor it's recommended you play through the **Aquaria editor tutorial** mod to get a feel for the basics. This is one of the default mods that come with the game.

***

The editor can be accessed by pressing _Tab_ during regular gameplay. The game is paused while the editor is open.

The bar that appears at the top displays useful information for the currently active editor mode and selected objects. Click it to open a menu with extra options. Most of them have key bindings, some don't. The [[Particle viewer|particle-viewer]] and [[Animation editor|animation-editor]] can be opened from here.

Note that by default you'll only be able to open the editor in mods; for vanilla maps it's blocked. You can enable developer mode as described in [Getting started](getting-started-with-modding#setup-aquaria-for-modding) in [[usersettings.xml]] to lift this restriction.

[OSE only] Mods can also choose to disable normal access to the editor by setting `blockEditor="1"` in the [[Mod main XML|mod-xml]] file to prevent the temptation of easy cheating. This setting is ignored when developer mode is on.

It's generally advised to save often when using the editor. Sometimes there are weird problems that are usually fixed when the map is reloaded, but for this to be effective you need to _actually save it before reloading_!

Most of the editor functions are mapped to hotkeys that are not displayed anywhere in-game. This page aims to be a complete collection of all available keyboard controls. To efficiently edit maps you'll have to learn them; it doesn't take long and is quite easy after getting used to the basics.

The mouse is mainly used to place and move things around, to adjust the size of objects, and to move the camera.

# Keyboard gotchas

Editor controls are hard-coded, that means you can't change them.

This wiki uses the [US keyboard layout](https://en.wikipedia.org/wiki/File:IBM_Model_M.png) as a reference. Remember that the US keyboard layout is not the only one in existence. 

If you use e.g. the [german keyboard layout](https://en.wikipedia.org/wiki/File:IBM_Model_M_1391403_keyboard.jpg) you'll have to adapt in your head.

### OSE version (using SDL 2)

OSE uses [scancodes](https://en.wikipedia.org/wiki/Scancode) to detect key presses, that means whatever label the key has doesn't matter, only it's location on the board.

This is usually what you want for editing purposes, as the keys are somewhat laid out to make sense. On a US-keyboard, that is.

### Older versions and OSE builds using SDL 1.2

SDL 1.2 does not support scancodes, therefore the system's keyboard layout matters. So if you use a non-US keyboard layout then keys to use a certain function might be located in different places. Or not. It actually depends on the operating system. It's up to you to figure out the differences when using an older version.

# Editor modes

The editor has 3 main operating modes:

* Tile edit mode (_F5_)
* Entity edit mode (_F6_)
* Node edit mode (_F7_)

Switch between modes by pressing _F5_-_F7_ keys.

# Common controls

* _F1_: Reload the map
* _Shift_ + _F1_: Load map, ask user for the name
* _F2_: Save map

* _W_/_A_/_S_/_D_, Hold _MMB_/Mouse wheel and drag: Move the viewport aroun_
* _P_: Place Naija on the mouse cursor
* _F9_: Toggle [[obstruction]] overlay
* _F10_: Open dialog to move all tiles from one layer to another layer
  * You need to use actual [[Layer numbers|layers]] here.
  * It's recommended not to use this (You can just zoom out a lot, select everything, and move the selection to the new layer)
* [OSE only] _F8_: Dump map grid as TGA file
  * This is useful to reconstruct a map template from a map XML file if the original map template was lost. The reconstruction is not perfect due to an unfixable bug. It's complicated. You will probably not need this.
* _PgUp_/_PgDown_, Mouse wheel: Zoom
  * OSE zooms to the cursor
  * Older versions zoom relative to the upper left corner of the map. Very inconvenient.
* _F_: Open text prompt. Entered text will be placed as Aquaria text tiles on the currently selected layer.

# Tile edit mode (_F5_)

![Tile edit mode](http://fg.wzff.de/pub/aquaria/wikidata/editmode-tiles.jpg)

When this mode is active, tiles on the currently active layer are highlighted (border around each tile; dot in the center). The border & dot of selected tiles are bright white; unselected tiles are grey.

There are two modes of selection in this mode. All operations normally affect the tile under the cursor on the currently active layer. Alternatively you can use _Alt_ to select multiple tiles, then all selected tiles will be affected. Tap _Alt_ to clear the multi-selection.

There is also the "ghost tile" that follows your cursor. It's the tile that will be placed when you press _Space_.

Key bindings:

* Press one of the [[Layer|layers]] keys to switch to that layer. Tiles on that layer will be highlighted by a white border.
* _Space_: Place tile
* _Backspace_/_Delete_: Delete tile(s)
* _E_/_R_: Cycle through [[tileset|tilesets]]
  * If nothing is selected: Cycle ghost tile to the next/previous tile in the tileset
  * If hovering a single tile: Change tile to the next/previous tile in the tileset
  * If multiple tiles are selected: Change each tile into its respective next tile in the tileset.
* [OSE only] _Shift_ + _Mouse wheel_: Much faster alternative to cycle through tiles.
  * Works the same way as _E_/_R_ except with a lot less keyboard hammering involved.
* Drag while holding _LMB_: Move tile(s) around
* _Shift_+[[Layer|layers]] key: Move tile(s) to that layer
* _Alt_+[[Layer|layers]] key: Show/Hide layer.
  * Particularly useful for the [[Dark layer|layers]] (_Alt_+_J_).
* _Shift_ + _LMB_: Clone tile under cursor
  * Multiple tiles: Clone all selected tiles, and select the new tiles
* Hold _RMB_ + drag mouse to the left or right: Rotate tile under cursor
  * Multiple tiles: rotate all tiles around the selection center.
* Hold _Shift_+_RMB_ + drag mouse to the left or right: Uniformly scale tile under cursor
  * Multiple tiles: scale all tiles around the selection center.
* Hold _Ctrl_ + drag mouse to the left or right over a tile: Rotate tile in 45° increments (useful for energy temple style maps where you need a lot of right angles)
  * Multiple tiles: Rotate all tiles around the selection center by 45° increments
  * This is quite fiddly and there's rarely a use case for this.
* _Shift_+_C_+_RMB_ + Drag mouse left/right: Stretch tile in X-direction
* _Shift_+_V_+_RMB_ + Drag mouse up/down: Stretch tile in Y-direction
* [OSE only] _Shift_+_X_+_RMB_ + Drag mouse left/right: Adjust texture repeat scale
  * Only effective if tile texturing is in **repeat** mode (_L_)
  * Because _X_ is also used for other things unless _Shift_ is held, be careful not to accidentally press _X_:
    * Hold _Shift_ first, **then** press _X_, then move the mouse, release _X_, **then** release _Shift_
* _T_: Flip tile under cursor horizontally (does not respect multi-selection)
* _Y_: Flip tile under cursor vertically (does not respect multi-selection)
  * It's recommended not to use this. The same orientation can be achieved by flipping horizontally and then rotating by 180°.
* _X_: Move tile to the front in the current layer (draw over everything else)
* _Z_: Move tile to the back in the current layer (draw under everything else)
* _C_/_V_ : Align tile(s) to grid boundary
  * Not sure why this function exists, seems redundant and fiddly
* Hold _Alt_ and drag the mouse to select multiple tiles. Think that this spans an invisible selection rectangle between where the cursor was when you pressed _Alt_ and where the cursor is now. All tiles inside of this rectangle are selected until you release _Alt_.
  * Tap _Alt_ to clear the multi-selection
* _Home_: Set ghost tile to [[Tile 0|tilesets]]
* _End_: Set ghost tile to the last entry in the [[tileset|tilesets]]
* Arrow keys (_Up, _Down_, _Left_, _Right_): Tap once to move the tile by [[1 unit|default-distances]].
* Numpad 0-9: Set [[tile effect|tile-effects]] for selected tile(s)
* **I**: Set tile [[obstruction]] to **Hurt** (Hurts when touched), or unset
  * Visible in yellow on the obstruction overlay (_F9_)
* _O_: Cycle through normal [[obstruction]]types
  * Visible in red/orange on the obstruction overlay (_F9_)
* _L_: Toggle texture repeat mode for tile under cursor
  * Ignores multi-selection
  

# Entity edit mode (_F6_)

![Entity edit mode](http://fg.wzff.de/pub/aquaria/wikidata/editmode-entities.jpg)

There is no multi-selection in entity edit mode. Also not all entities have a selection rectangle. (It depends on whether an entity is simply a tile graphic or has a skeletal model. If there's a skeleton, the tile graphic is invisible, and so is the border.)

About entity placement: Most entities you can spawn move around in some way. This means that once you save the map, some entities might not be anymore where you placed them. **Fear Not!** Entities retain their initial placement point; that's what's saved in the map.

The initial placement point gets updated when you grab an entity and move it somewhere manually.
If in doubt, reload the map and immediately afterwards enter the editor, then all entities are probably close to where they are originally placed.


Key bindings:

* Drag while holding _LMB_: Move currently hovered entity around
* _Ctrl_ + _E_: Open entity selection screen. For some reason this does not work when the cursor is hovering over an entity.
  * Click an entity to select
  * Alternatively, press _Space_ while hovering an entity. This will select it and close the selection screen.
  * Press _E_/_R_ to cycle through [[entity groups|entity-groups]]
  * Press _Esc_ to close
  * [Windows only] _Double click left_: There used to be a function to open the entity script file in the associated text editor, but it's broken for mods.
* _Space_: Place entity
* _Backspace_/_Delete_: Delete entity
  * If you're using a pre-OSE version and the entity is not from the vanilla game, this will crash.
* _Ctrl_ temporarily rotates an entity to 45° increments but it doesn't seem to be permanent.


# Node edit mode (_F7_)

![Node edit mode](http://fg.wzff.de/pub/aquaria/wikidata/editmode-nodes.jpg)

[[Nodes|nodes]] are displayed as a semi-transparent overlay. Positions that comprise a node are displayed as salmon-colored, connected circles.

The area of a node is semi-transparent purple and can be either circular or rectangular.
If circular, the X (horizontal) axis of the node defines its diameter (the Y axis is not used then).

There is no multi-selection in node edit mode.

Key bindings:

* Drag while holding _LMB_: Move currently hovered node around
* Drag while holding _Shift_ + _RMB_: Change node area size
  * Left/right: X axis / diameter
  * Up/down: Y axis
* _Space_: Append a position to the currently hovered node
* _Ctrl_ + _Space_: Create a new node
* _Shift_ + _Space_ / _Shift_ + _LMB_: Clone currently hovered node
* _N_: Change node label
* _Y_: Toggle between circular and rectangular area.
* _T_: Reverse the path (positions)
* _Backspace_/_Delete_: Delete currently hovered position. If this is the only position left, delete the node.

# Reloading a map

On map (re)load via the editor, the OSE version additionally reloads the following:

* [[Particle data|particles]]
* [[Shot data|shots]]
* [[Entity groups|entity-groups]]
* [[Tile effects|tile-effects]]
* [[Song data|songs]]
* [[Game strings|stringbank]]

So in any case, if you changed some data or the editor spazzed out, in most cases you can just save & reload the map and carry on.

Previous versions need to reload data manually via the [[Debug menu|debug-menu]], but this will not reload everything of the above list.

Particle data can also be reloaded in the [[Particle viewer|particle-viewer]].

