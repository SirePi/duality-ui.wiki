# Controls
A Control is the smalles unit of interaction with the UI; it currently comes in two flavors: 
* Controls
* ControlContainers

## States
A Control has 4 States, which affect its [[Appearance|Appearance]] and potentially its response to input:
* Normal - the default state; it's how it looks when at rest and is not currently being interacted with in any way.
* Hover - once the mouse goes inside the Control's area, its status changes to Hover. Again, there shouldn't be anything else happening other than using another kind of visual representation.
* Active - the Control has the focus, and is ready to be, or actually being, interacted with. 
* Disabled - the Control has been disabled and should not respond to any event. Keep in mind that it's still potentially receiving Hover and Active status changes, and events: it's your job, if you decide to create a new Control, to manage this situation.

## Controls
Each of these derive from the base Control class, and provide input-based functionalities in a variety of flavors:
* [[Button|Button]]
* [[ToggleButton|ToggleButton]]
* [[CheckButton|CheckButton]]
* [[RadioButton|RadioButton]]
* [[TextBox|TextBox]]
* [[TextBlock|TextBlock]]
* [[Separator|Separator]]
* [[HorizontalScrollBar|HorizontalScrollBar]]
* [[VerticalScrollBar|VerticalScrollBar]]
* [[ProgressBar|ProgressBar]]
* [[ListBox|ListBox]]

## ControlContainers
ControlContainers also derive from Control, but are specifically tailored to contain other Controls and layout them in the screen (even other ControlContainers, to create complex layouts).
The ones currently available are
* [[CanvasPanel|CanvasPanel]]
* [[GridPanel|GridPanel]]
* [[DockPanel|DockPanel]]
* [[StackPanel|StackPanel]]