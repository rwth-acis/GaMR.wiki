# Buttons

> Note that there is a template available which can be used to create new buttons and menus.

The framework offers three types of buttons:

## Standard Button

This button can display an icon and a text caption.
The `FocusableButton` button component realizes its behavior: If the user focuses the button with the gaze cursor, the button gets highlighted by a frame. Furthermore, the button reacts with a slight backwards-movement if the button is pressed down.

> If the button is pressed, it moves backwards and stays pressed until the user releases the button. When placing the button, make sure that there is enough space behind the button so that it does not move behind another object or collider.

## Check Button

The check button is an extension of the standard button. Additonally, it has a "LED" which can display a on/off state which is changed by pressing the button. This functionality is implemented in the `FocusableCheckButton` class.

##  Caption Button

The caption button is an extension of the standard button. It has a second text label where an additional value can be displayed, e.g. a user setting. This functionality is implemented in the `FocusableCaptionButton` class.

## Button Design Guidelines

> The design guidelines are only relevant if the button is designed from scratch while using the button classes. However this is not recommended as there is a template available which can be used as a starting point.

`FocusableButton` and all classes which inherit from this expect certain objects and naming conventions in order to manipulate the button in the correct way:

- Make sure that the button component, e.g. `FocusableButton` is placed on the game object which encapulates all button components, i.e. on the main button object and not on any children.

The following child game objects of the button are used to realize functionalities. `FocusableButton` or any of its inheritants try to find them by their name. The names of the game objects should match the names denoted here (including capitalization).
