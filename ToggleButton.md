# ToggleButton
A ToggleButton is a button that, when clicked, toggles between _Toggled_ and _(not)Toggled_ state. When _Toggled_, the button appears **Active**. **Derives from** [[Button]]

In addition to the Button's base properties and delegates, it also exposes:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Toggled** - indicates if the ToggleButton is currently in its Toggled status or not.
* ![Delegate](https://github.com/SirePi/fatcow/raw/master/lightning.png) **ToggleChangeEventHandler** - a handler that gets called whenever the ToggleButton's Toggled property gets set, irregardless of its previous value; i.e. going from _true_ to _true_ will still execute the handler.