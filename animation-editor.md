The animation editor can be accessed from the main editor menu (when within a mod, press _Tab_ to open the editor), then click on the text at the top. The menu entry is near the bottom.

_Warning: Save your map before you enter the animation editor!_ Entering the animation editor unloads the current map and you will lose changes if you don't save!

_Compatibility note_: This article describes the OSE version. Older versions have a severely crippled animation editor that is a pain to use. Don't!


# Getting started with animating

See [animation tutorial](animation-tutorial).


# User interface

The box in the middle displays the currently loaded animation. Only one animation can be loaded at a time.

The one line of text above and below the box display information about the currently selected bone.

The vertical lines at the bottom form a timeline. The default spacing is 0.1 seconds per tick.

Most of the buttons have a hotkey assigned but some don't.

## Buttons without hotkeys

* __CLONEKEY__ - Duplicates the current keyframe and places the copy right to the current keyframe.
* __REVERSEANIM__ - Pretty much what it says on the tin. Doesn't move keyframes, just swaps the content. There is rerely a reason to use this.

* __DELETEKEY__ - Delete current keyframe. Can not delete the first keyframe. If you want to delete the first keyframe, move it to the right so that it's no longer the first keyframe, then delete it.
* Unit __DOWN/UP__ - Change timeline to show one tick every <unit> seconds.
* Grid __DOWN/UP__ - Change spacing between ticks to fit longer animations on the timeline.


# Controls

## General notes

* Click keyframes with the mouse to select them
* Drag keyframes with the mouse to move them on the timeline

## Global keys

* ___F1___ - Load animation by name
* ___Ctrl+S___ - Save current animation
* ___F5___ - Load skin by name
    * _Warning_: This applies the skin on top of the currently loaded skeleton. This _does_ change textures recorded in the animation file if you save afterwards.
* ___M___ - Selection mode
    * The first mode selects the bone that is closest to the mouse (red highlight).
    * The second mode selects bones with the keyboard. Press arrow up or down to cycle through bones (blue highlight). There is probably no reason to use this mode, ever.
* ___B___ - Toggle bounding boxes and center points
* ___E___ - Toggle between [[normal edit mode|#normal-mode]] and [[strip edit mode|#strip-edit]].
    * Normal mode = grey background
    * Strip mode = blue background
* ___Enter___ - Start animation (from the beginning)
* ___Shift+Enter___ - Stop animation and reset
* ___PageUp/PageDown___ - Cycle through animations
* ___Ctrl+C___ - Copy current keyframe
* ___Ctrl+V___ - Paste current keyframe
    * Note that you can't copy/paste between multiple instances of Aquaria. This doesn't actually use the clipboard.
* ___Left/Right___ - Select prev/next keyframe
* ___L___ - Change [[interpolation style|#interpolation-style]] of the current keyframe.
* ___A___ - Set all bones to visible.
    * _Caution_: Some bones may be intended to stay hidden. If you save while a previously hidden bone is visible the bone will not be saved as hidden! This means that on subsequent loads, the bone will show up normally. The only way to fix this is to go into a text editor, add the __rq="0"__ property to the offending bone(s), and reload the file in the animation editor.
* ___Middle mouse button___ - Move viewport. This does not move the animation itself.

## Bone-specific keys
These apply to whichever bone is currently selected. Each function can be combined with modifier keys that change which keyframes are affected.

* ___D___ - Negate rotation
* ___R___ - Reset rotation to 0
* ___P___ - Reset position to 0 (this snaps the bone right onto its parent).
* ___N___ - Hide bone. A hidden bone is excluded from mouse selection. This state is temporary and will not be saved to the file, unless the bone was set to hidden when the file was loaded (__rq="0"__ property).
* ___Drag left mouse button___ - Move bone
* ___Drag right mouse button___ - Rotate bone
* ___Space___ - Copy bone configuration (position, rotation, strip data) to the next keyframe.

### Modifier keys

* _None pressed_ - Affect only the current keyframe, in the current animation.
* __Shift__ - Affects all keyframes in the current animation (= all keyframes on the timeline).
* __Shift+Ctrl__ - Affects _all_ keyframes in _all_ animations.


# Workflow

TODO

## Normal mode

TODO

## Strip edit mode

TODO

## Grid edit mode (2023 update)

TODO


# Anatomy of an Animation (XML) file

Example:

```xml
<AnimationLayers>
    <AnimationLayer />
</AnimationLayers>
<Bones>
    <Bone idx="1" gfx="singbulb/bulb" pidx="-1" name="bulb" fh="0" fv="0" gc="1" cr="0" cp="0 0" />
    <Bone idx="0" gfx="singbulb/base-0001" pidx="-1" name="base" fh="0" fv="0" gc="1" cr="0" cp="0 0" />
    <Bone idx="2" gfx="Particles/glow" pidx="1" name="glow" fh="0" fv="0" gc="0" cr="0" cp="0 0" sz="6 6" rb="0"/>
</Bones>
<Animations>
    <Animation name="idle">
        <Key e="0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 0 1 -1 -48 0 0 " />
    </Animation>
</Animations>
```

## Animation layers

An animation is made of multiple simultaneously playing _layers_ that can _include_ or _ignore_ certain bones,
eg. you can play one animation that affects the upper body while playing another animation that affects the legs.

At least one animation layer must exist. In most cases you will not need special behavior so you can leave it at the default:
```xml
<AnimationLayers>
    <AnimationLayer />
</AnimationLayers>
```

When nothing is specified, an animation layer affects all bones. 

Compare this to the animation layers in _naija.xml_:
```xml
<AnimationLayers>
    <AnimationLayer />
    <AnimationLayer ignore="6 7 8 9 12 13 " />
    <AnimationLayer ignore="0 2 3 4 5 6 7 8 9 10 11 12 13 " />
    <AnimationLayer name="flourish" />
    <AnimationLayer />
    <AnimationLayer ignore="0 1 2 4 5 6 7 8 9 10 12 13 " />
    <AnimationLayer ignore="6 7 8 9 12 13 " />
    <AnimationLayer ignore="0 2 3 4 5 6 7 8 9 10 12 13 15 16 " name="HeadOverride" />
</AnimationLayers>
```
Each anim layer is indexed starting from 0. Higher (ie. further down) animation layers override lower anim layers, ie. the topmost anim layer with an active playing animation wins.
An animation layer that does not actively play an animation is ignored.
This is evaluated for each bone separately.
Note that the animation editor always plays its animation on layer 0, therefore you should always leave it at the default `<AnimationLayer />` and not exclude any bones.

NB: The <b>ANIMLAYER_*</b> constants as defined by [ScriptInterface.cpp](https://github.com/AquariaOSE/Aquaria/blob/master/Aquaria/ScriptInterface.cpp)
refer directly to the animation layers as defined by naija.xml.
It's recommended not to change the anim layers in naija.xml because the game expects them to exist in this order.

To modify the anim layers: Use a text editor! The animation editor does not touch them.

## Bones

The `<Bones>` section has all the bones that take part in an animation.
This section can also not be modified with the animation editor and you'll need a text editor to modify bones.

### Bone attributes (and their defaults)

- __idx__ - Numeric index of the bone. Used by Lua function *entity_getBoneByIdx()*. Must be unique. Does not need to be ordered, and you can leave holes in your numbering, but don't use negative indices.
- __gfx__ ("") - The texture name to use (without file extension, as usual).
- __name__ ("") - Sometimes it's useful to reference bones by name. Leave empty if not needed.
  It's certinly easier to name a bone "Head" than to remember the ID for each different skeleton that has a head. Used by Lua function *entity_getBoneByName()*.
- __pidx__ - _idx_ of parent Bone. Set this to attach this bone to a parent, so that when the parent moves, this bone moves with it.
  Think of it like your arm (attached to the body), and when you move it around the lower arm follows, and the hand follows the lower arm, etc.
  (The skeleton is actually a [Scene graph](https://en.wikipedia.org/wiki/scene_graph)).<br />
  Use `parent="-1"` to denote a root bone (that is not attached to a parent). You need at least one root bone in each animation.<br />
  The parent bone obviously needs to exist or bad things may happen.
- __fh__ (0) - Set to 1 to flip bone horizontally. It is recommended not to use this and make a flipped version of the texture instead.
- __fv__ (0) - Set to 1 to flip bone vertically. Definitely avoid using this because it doesn't do what you think it should do.
- __gc__ (0) - Set to 1 to generate a collision mask for this bone. Use for bones that should partake in skeletal collision.
  <br />(See also: `entity_handleShotCollisionsSkeletal` and the `entity_collideSkeletal*()` family of Lua functions). 
- __cr__ (0) - Collide radius. Can be used instead of `gc=` if a simple circle collision is enough.
- __sz__ ("1 1") - Scale factor; __TWO__ values. Affects children. Use the same value for both X and Y direction for a uniform scale.
- __rq__ (1) - Render quad. Set to 0 to not render the bone by default. Can be changed later with `bone_setVisible()`.
- __rbp__ (0) - Render before parent. Normally a bone is drawn after its parent (ie. on top of it). This flag inverts this so the bone is drawn underneath the parent.
- __sel__ (1) - Selectable. Set to 0 to make this bone non-selectable to make sure you don't accidentally grab and move it.
- __pass__ (0) - Layer pass. Higher numbers get drawn more in front regardless of the parent/child hierarchy.
  This is an advanced setting, make sure you understand the [draw order](#skeleton-draw-order) first!
- __prt__ ("") - Attaches particle effects to the bone. The particle effects are initially disabled but can be controlled with a bone command.
  The string is a list of (slot, name) pairs, ie. `"0 explode 1 fire"` will allocate two slots, IDs 0 and 1 with a particle effect each.
- __strip__ - Enable bone `strip` mode. Two numbers; the first is 1 if vertical, 0 if horizontal; the second is the number of segments. Incompatible with __grid__.
- __grid__ - Enable bone `grid` mode. Two numbers, the size of the grid points in X and Y directions. Each must be  >= 2. Incompatible with __strip__.
- __io__ ("0 0") - Two numbers. Sets internal offset of bone (ie. shift away from the center without changing the rotation point).
  Similar to __offx__ / __offy__, but does not affect children.



Less commonly used attributes:

- __c__ (1) - Enable collision. Can be set to 0 to explicitly disable collision even if `cr` or `gc` are set.
- __offx__, __offy__ (0) - Offset the bone from its center. This offset affects child bones.
- __rt__ (0) - Repeat texture. Set to 1 to enable repeating texture mode. Can use `quad_setRepeatTexture()` instead.

## Animation section

Each animation has an entry here, of which each is a list of keyframes.

The `<Key e=...` attribute stores the rotation, position and whatever values for all bones in the animation.
You can use `<Key cmd="..."` to issue additional _bone commands_ when that keyframe is reached.

### Bone commands

All bone commands are permanent and once used, change the skeleton for all subsequently played animations for a single entity. Use them carefully and only if really necessary.
Each bone command starts with the bone index it refers to (as set via `<Bone idx=`), followed by a string starting with _"AC"_ that specifies the action.
Additional parameters may follow; depends on the command.

- __bone AC_PRT_LOAD file__ - Change a particle effect slot to a different particle effect. Slot must have been allocated first.
- __bone AC_SND_PLAY file__ - Plays a sound effect. It's not attached to a bone or anything, so the bone ID is useless here.
- __bone AC_FRM_SHOW frameID__ - Change bone texture. Uses the texture of the frame with that ID. Need to have bone frames specified, otherwise this has no effect.
- __bone AC_PRT_START slot__ - Start particle effect in that slot ID.
- __bone AC_PRT_STOP slot__  - Stop particle effect in that slot ID.
- __bone AC_SET_PASS pass__ - Change layer pass of bone.
- __bone AC_RESET_PASS__ - Reset layer pass to the original `<Bone pass=` value

Unknown commands are ignored.

When you use bone commands, make VERY sure they follow the format (__bone cmd [params...]__), because if one thing is read incorrectly it will cause the parser to trip up,
populate the wrong fields, not recognize anything, and subsequently ignore everything.

Note that instead of a single long string:

```xml
<Key cmd="1 AC_FRM_SHOW 3 27 AC_FRM_SHOW 1 7 AC_SET_PASS 1 12 AC_SET_PASS 1 8 AC_SET_PASS 2 9 AC_SET_PASS 2" e="..." />
```

You can break it into multiple lines:

```xml
<Key cmd="
1 AC_FRM_SHOW 3
27 AC_FRM_SHOW 1
7 AC_SET_PASS 1
12 AC_SET_PASS 1
8 AC_SET_PASS 2
9 AC_SET_PASS 2
" e="..." />
```

The parser doesn't care and it's much easier to see the individual commands that way.

## Skeleton draw order

Note that drawing a bone first means it may get overdrawn by other bones drawn after it.
So to have bones appear on top of everything, you want them drawn as late as possible.

The following rules apply, in this order, recursively:

- For each _layer pass_:
  - Scan the bone list top to bottom
    - For each _root_ bone (ie. those with `pidx="-1"`):
      - drawBone(_root_)

And _drawBone(**b**)_ does this:

  - Scan the bone list top to bottom:
    - If a bone has _**b**_ as parent and `rbp="1"`:
      - drawBone(that bone)
  - If _**b**_ has `pass=` equal to current _layer pass_:
    - Draw _**b**_ to the screen
  - Scan the bone list top to bottom:
    - If a bone has _**b**_ as parent and `rbp="0"`:
      - drawBone(that bone)

If you want your skeleton to be drawn precisely in a specific way you need to take care of the correct bone ordering.

The layer pass depends on the layer that the entity is on. For most layers there is only a single pass with id 0,
but by default LR_ENTITIES goes from passes -2 to 5, inclusive.

You can use the Lua function `setLayerRenderPass()` to change a layer's begin and end pass but that comes at a cost of overall render performance.

Here are some rules of thumb that make the above easier to remember:

- Bones with a greater _layer pass_ are drawn on top of bones with a lower _layer pass_
- Bones towards the end of the list are drawn later.
- Bones with `rbp="1"` are drawn earlier


# Common problems, Q&A

* _Help, I've set `<Bone sz=` and now it's gone_
  - Make sure you pass in TWO values, one for X and one for Y directions: `<Bone sz="1.5 1.5" .../>`
  - If it's only one value, the other is interpreted as zero, so it's squished infinitely thin and you can't see it.

* _Help, I'm moving one bone around and another unrelated bone follows whenever I release the mouse button?!_<br />
This can happen if two (or more) bones accidentally share the same ID. Check that bone IDs are unique.
To fix this, pick the bone that is less annoying to animate, change its ID to something unique in a text editor, then reload the animation.
You'll need to fix all animations but the _Shift_ and _Shift+Ctrl_ modifiers should help to get this done quickly.

* _Help, i modified the anim XML by hand and now it doesn't load anymore!_<br />
  Your edits probably added an error, making the XML invalid. Check that:
  - Each `<Tag>` is properly closed with `</Tag>`
  - Each single-line tag is closed at the end (`<Bone attributes=... />` - note the trailing __/__)
  - Attributes appear only once in a tag (`<Bone idx="0" rq="1" gc="0" rq="0">` is invalid, since `rq` appears twice)
  - Attributes must be quoted, `idx=0` is invalid, should be `idx="0"`.

* _Help, i modified the anim XML by hand and now the game crashes when trying to load it?!_
  - Check that all bones referenced with `pidx="..."` exist
    - `pidx="-1"` for no parent is fine too
  - Check that you didn't set any bone's `idx=` and `pidx=` to the same value
  - Check that you didn't create a cycle - ie. if you have two bones like this: `<Bone idx="0" pidx="1" ... />` and `<Bone idx="1" pidx="0" ... />`
   they try to set one another as parent and that will crash. Always make sure that following all `pidx` links will eventually lead to a bone with `pidx="-1"`.


* _I've set a bone's `pass=` to something other than 0, in the editor it's fine but in-game that bone doesn't show up?_
  - Make sure the entity is spawned on LR_ENTITIES. This is the default if you don't move it in the entity script.
  - If you really want the entity on another layer, make sure that that layer has the correct pass limits set -- use `setLayerRenderPass()`.
  - NB: The animation editor spawns its animation puppets on LR_ENTITIES. If you use non-standard layer pass limits then you'll want to make sure that the pass limits of
    LR_ENTITIES are set to cover the full range of render passes any of your animations use, otherwise you won't see those bones that exceed the pass limits.

* _I've set up bones to render across different layer passes and it's working in the editor, but in-game the passes are completely ignored?_
  - Make sure that the entity script doesn't call `entity_setRenderPass()` -- if the _entity_ has a render pass set, all bones will use the render pass of the entity they belong to and ignore their own.
    This is special-cased in the engine for backwards compatibility reasons, and there's hardly any reason to set a render pass for an entire entity at once. Use bone passes and never set entity passes.
