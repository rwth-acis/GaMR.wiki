# Menus

The menus consist of a visual component and the functional logic. The visual aspects are represented using Unity's game objects and are composed of [buttons](https://github.com/rwth-acis/GaMR/wiki/Buttons) which are created from the [button template](https://github.com/rwth-acis/GaMR/wiki/Button-Template).

The logical functionality is implemented in a script which is usually attached to the uppermost game object of the menu.

## Structure of the Menu Script

The menus inherit from `BaseMenu`.  This class already implements the basic functionality to react on localization.

### Start Method

The menus implement a start method which is automatically called by Unity once the menu is instantiated. Usually, the start method calls the button initalization method.

### Button Initalization

Once the menu is instantiated, the menu scripts store references to the menu's button scripts. They are searched by the name of the button's game object and can later be used to manipulate the buttons.
Additionally, the buttons `OnClick` methods are specified in order add functionality to the button.
Finally, the language on the buttons is updated.

### Language Update


## See Also

- [Button Template](https://github.com/rwth-acis/GaMR/wiki/Button-Template): Description of the button template which is the basis for buttons on the menus
- [Buttons](https://github.com/rwth-acis/GaMR/wiki/Buttons): Description of the different implemented buttons
- [Localization Manager](https://github.com/rwth-acis/GaMR/wiki/LocalizationManager): Sets the menu's language
