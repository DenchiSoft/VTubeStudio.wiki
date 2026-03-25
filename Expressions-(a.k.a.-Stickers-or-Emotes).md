
## Creating Expressions

Expressions allow you to set Live2D parameters to certain values using hotkeys. Using expressions, you can for example trigger different facial expressions, costume changes or modify tracking behavior using **add/multiply** modes for expression parameters.

Expressions can be set up directly inside of VTube Studio on the **"Hotkeys"** tab.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/expression_editor_1_b.png]]

From here, you can either **create a new expression**, **edit existing expressions** or **automatically create hotkeys for all expressions that don't have hotkeys yet**. You can also **turn on/off expressions** here without using hotkeys.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/expression_editor_2_b.png]]

When editing expressions or creating new ones, the following window is shown. Select/Deselect the Live2D parameters that you want to be part of the expression. You can't use physics output parameters in expressions because their value is overwritten by the physics system.

Saving a new expression will create an `.exp3.json` file in your model's directory. If you already have expressions in a separate folder for your model, VTube Studio will use that folder for new expressions.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/expression_editor_3_b.png]]

The folders you can see there are the same folders you (or your rigger) set up in the _Live2D Cubism Editor_. They are only available if the `.cdi3.json` file was exported with the model.

_Note:_ Alternatively, expressions can be created using the **Live2D Cubism Viewer**. You can download it for free as part of the Live2D Cubism Editor: https://www.live2d.com/en/download/ 

## Using Expressions

To use the expressions in VTube Studio:

1. Create a new hotkey inside of VTube Studio as explained in the chapters about hotkeys.
2. Use the hotkey type "Set/Unset Expression"
3. Select your expression file from the list. If you can’t find it there, make sure the _.exp3.json_ file is in the same folder as your VTS model file or in a subfolder of it.
4. Your hotkey is now fully set up. You can use either your keyboard or the on-screen buttons to activate and deactivate it. 

## Turning Expressions On/Off

As explained above, you can use hotkeys to turn your expressions on/off. However, you can also directly toggle them by selecting "Turn Expressions on/off" in the expression editor menu.

From this menu, you can turn expressions on/off manually and also click the keyboard icon to directly create/remove/modify hotkey key combinations for each expression. If a given expressions doesn't have a hotkey yet and you set a key combination here, a hotkey will be automatically created for it in your model.

This menu is also available for items (in the [item settings](https://github.com/DenchiSoft/VTubeStudio/wiki/Between-Layer-Item-Pinning)), so you can set up expressions directly for your loaded items easily and set hotkeys for the items as well.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/expression_editor_4_b.png]]

## Expression Parameter Modes

By default, setting a parameter value in an expressions will just set the Live2D parameter to that value. However, you can change this "mode" for each parameter in an expression.

The following modes are supported:
* **Overwrite:** Default mode. Just sets the parameter to the set value.
* **Add:** Adds the set value to the parameter.
* **Multiply:** Multiplies the parameter with the set value.

The "multiply" mode can for example be used to invert tracking values by setting a multiplier of `-1`.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/mult_param_example.gif]]

The Add/Multiply stack for a given parameter is calculated and applied **after everything else**. For example:
* If you have two expressions that apply a `0.5` multiplier to the Live2D parameter `ParamA`, the final multiplier will be `0.25` for this parameter.
* If after applying tracking, animations, etc. the Live2D parameter `ParamA` has a value of 10 and there is a multiplier set for it to `0.5` using an expression, the final value will be 5.

**Note:** For a given parameter, all multiplications are applied first, after that all additions are applied.

The mode can be changed by clicking the mode icon.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/expression_editor_5_b.png]]

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/hint_top.png]]
[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/bunny_point.png|alt="Important Point!!"|height=59px|width=189px]]<br/>
When multiple hotkeys modify the same Live2D parameter, the value of the last activated hotkey is used. When you then deactivate the "last" hotkey, the value is returned to the value of the "previous" hotkey. When all hotkeys that modify a certain Live2D parameter are deactivated, that parameter is returned to the value from the animation, the value from face tracking or the default value.

The exception to that are parameters in expressions that have the **add** or **multiply** mode set. These are always all applied at the same time.

More on this in the chapter:

[Interaction between Animations, Expressions, Face Tracking, Physics, etc.](https://github.com/DenchiSoft/VTubeStudio/wiki/Interaction-between-Animations%2C-Tracking%2C-Physics%2C-etc.)
[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/hint_bottom.png]]

## Model Parameter Customization and Localization

TODO