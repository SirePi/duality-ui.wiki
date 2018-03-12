A ToggleButton is a button that, when clicked, toggles between _Toggled_ and _(not)Toggled_ state. When _Toggled_, the button appears **Active**. **Derives from** [[Button]].

In addition to the Button's base properties and delegates, it also exposes:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Toggled** - indicates if the ToggleButton is currently in its Toggled status or not.
* ![Event](https://github.com/SirePi/fatcow/raw/master/lightning.png) **OnToggleChange**(ToggleButton toggleButton, bool previousValue, bool newValue) - an event that gets fired whenever the ToggleButton's Toggled property changes; i.e. going from _true_ to _true_ will not fire the event.