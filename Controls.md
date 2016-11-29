# Controls
A Control is the smalles unit of interaction with the UI; it currently comes in two flavors: 
* Controls, and
* ControlContainers

## Controls
A Control has 4 states, which affect its [[Appearance|Appearance]] and potentially its response to input
1. Normal - the default state; it's how it looks when at rest and is not currently being interacted with in any way.
2. Hover - once the mouse goes inside the Control's area, its status changes to Hover. Again, there shouldn't be anything else happening other than using another kind of visual representation.
3. Active - the Control has the focus, and is ready to be, or actually being, interacted with. 
4. Disabled - the Control has been disabled and should not respond to any event. Keep in mind that it's still potentially receiving Hover and Active status changes, and events: it's your job, if you decide to create a new Control, to manage this situation.
