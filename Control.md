A Control is the smalles unit of interaction with the UI; it currently comes in three distinct flavors: 
* **Controls**
* **[[CompositeControls|CompositeControl]]**
* **[[ControlsContainers|ControlsContainer]]**

It exposes a number of properties, the most useful ones being the following:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Size** - the *desired* size, in pixels, that the control should keep. It can change, depending on the configuration, and the kind of ControlContainer it is placed into and, in some cases, it can even be left to its default value.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Position** - the position of the control relative to its parent (either the game window, or another Control); usually this can be ignored, unless you are placing your control inside a CanvasPanel, or it's the root ControlContainer in the UI, and it's not a Fullscreen UI.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **ActualSize** and **ActualPosition** are to be considered as read-only properties, although they are not. They are automatically recalculated each frame and represent the actual size and global position on screen of the Control.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Name** - a custom Name for the Control, in case you need to identify it later.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Appearance** - the [[Appearance]] of the Control.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **TemplateName** - it's used in combination with a [[Skin]], and determines its Appearance and configuration. If not set, the Control will look for a template with the same name as its Type's Name.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Status** - the [[State]] of the Control
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Visibility** - the visibility state of the Control (**Visible**, **Hidden**, **Collapsed**). A Collapsed control takes no space.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Tag** - a generic Object tag property, useful for keeping additional data.

Then, there are the layout properties
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Cell** - it's used in combination with a GridPanel parent. It lets you set the Control's size and position inside a grid. Supports **Row**, **Column**, **RowSpan** and **ColumnSpan**
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Docking** - it's used in combination with a DockPanel parent. It lets you set the Control's docking side, and affects its size and position.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **StretchToFill** - if set to _true_ (default value), lets the Control take all the available space in its assigned layout slot.

In addition to properties, there are a number of virtual methods that can be overridden if needed:
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **OnBlur** - when the Control loses the focus.
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **OnFocus** - when the Control gains the focus.
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **OnKeyboardKeyEvent** - when a Key was pressed or released while the Control was focused.
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **OnMouseButtonEvent** - when a MouseButton was pressed or released while the Control was focused.
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **OnMouseEnterEvent** - when the mouse enters the Control's area.
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **OnMouseLeaveEvent** - when the mouse leaves the Control's area.
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **OnUpdate** - called each frame

Finally, there are a couple of delegates that can be used:
* ![Delegate](https://github.com/SirePi/fatcow/raw/master/lightning.png) **FocusChangeHandler** - which is called when the Control gains or loses focus
* ![Delegate](https://github.com/SirePi/fatcow/raw/master/lightning.png) **UpdateHandler** - which is called on each frame (same as OnUpdate, but less disruptive, as you can attach more than one handler)