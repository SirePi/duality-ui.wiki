# Control
A Control is the smalles unit of interaction with the UI; it currently comes in two flavors: 
* Controls
* ControlContainers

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