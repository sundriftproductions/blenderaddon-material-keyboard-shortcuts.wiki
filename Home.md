# Introduction

**Material Keyboard Shortcuts** is a Blender add-on that will cycle through the alpha value for all Principled BSDF materials of the currently-selected object.

# Installation

1. Move the `material_keyboard_shortcuts` directory inside Blender's `\scripts\addons\` directory, e.g. `C:\Programs\blender\2.93\scripts\addons\`.
2. Open Blender, then go to `Edit -> Preferences`. The Blender Preferences window will appear.
3. Click the `Add-ons` tab.
4. Search for the words `material keyboard` and check the checkbox for `System: Material Keyboard Shortcuts`.

![image](https://user-images.githubusercontent.com/11555816/183308378-ba5bae4d-ee93-4148-b01a-63e13d935191.png)

To run this, make a Blender keyboard shortcut and use the following command:
* `wm.material_keyboard_shortcuts_toggle_alpha_value`

If you want to call this manually from Python, use the following command: 
* `bpy.ops.wm.material_keyboard_shortcuts_toggle_alpha_value()`
