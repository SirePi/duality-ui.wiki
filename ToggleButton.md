# ToggleButton
A ToggleButton is a button that, when clicked, toggles between **Toggled** and _(not)_**Toggled** state. Derives from [[Button]]

In addition to the Button's base properties and delegates, it also exposes:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Toggled** - indicates if the Control is currently in its Toggled status or not.
* ![Delegate](https://github.com/SirePi/fatcow/raw/master/lightning.png) **ToggleChangeEventHandler** - a handler that gets called whenever the Control's Toggled property gets set, irregardless of its previous value; i.e. going from **true** to **true** will call the handler.