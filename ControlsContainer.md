A ControlContainer is a Control in charge of performing the layout of its children. **Derives from** [[Control]].
Both CompositeControls and ControlsContainers implment [[ILayout]] interface, which exposes a 
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **IsPassthrough** property that defines if "empty" areas of the Control should let the mouse click events pass through to the lower UIs, or not.

In addition to the Control's base properties and delegates, it also exposes:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Margin** - A [[Border]] object that defines the margin of the ControlContainer.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **ChildrenArea** - _Readonly_ - returns the area of the ControlContainer available for children Controls.

In order to add or remove children from the ControlContainer, the following methods are available:
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **Add** - Append a Control to the ControlContainer's children list.
* ![Method](https://github.com/SirePi/fatcow/raw/master/box_closed.png) **Remove** - Remove a Control from the ControlContainer's children list.

Both **Add** and **Remove** return the ControlContainer itself, so that method chaining can be performed.