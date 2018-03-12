InteractiveControls are a step above normal Controls, in that they support user interaction, while Controls are usually only used for presentation.

In addition to the Control's base properties and events, it also exposes:
* ![Event](https://github.com/SirePi/fatcow/raw/master/lightning.png) **OnFocusChange**(Control control, bool isFocused) - which is called when the Control gains or loses focus.
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **OnFocus** - which is called when the Control gains focus.
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **OnBlur** - which is called when the Control loses focus.
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **OnKeyboardKeyEvent**(KeyboardKeyEventArgs args)
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **OnMouseButtonEvent**(MouseButtonEventArgs args)