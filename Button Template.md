# Button Template

A button template was developed for the framework in order streamline the design process of new menus.

The template can be found under "*Assets/Prefabs/Button*". It possesses a number of scripts which adapt the button to different configurations.

## Button Scaler Component

The size of the button can be changed using the scale property of the game object. The button will dynamically adapt to the new scale and re-scale the frame. It is recommended to only scale the icon along the Y axis and Z axis. Scaling along the X axis is allowed but it requires manual repositioning of the child game objects so that they do not overlap with the button's background.

**Explanation of the settings**
* **Icon Size**: Sets the size of the button's icon. Scales the icon proportionally. Note that this overwrites the game object scale of the child object which displays the icon.
* **Flip Icon [X/Y]**: The icon is a sprite and so it is possible to mirror the icon along the image's 2D X or Y axis. Note that this setting overwrites the "*Flip [X/Y]*" setting on the icon's sprite renderer.
* **Caption Size**: Scales the caption game object proportionally. Note that this setting overwrites the scale of the child object which displays the caption text.
* **LED Size**: Sets the size of the LED which is used for the Check Button.

## Further Information

The button types and the structure of the button itself is described [here](https://github.com/rwth-acis/GaMR/wiki/Buttons).
