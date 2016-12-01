A ListBox is a complex Control which includes a ScrollBar and a number of ToggleButtons, and is used to select one or more items from a list. **Derives from** [[CompositeControl]].

In addition to the CompositeControl's base properties and delegates, it also exposes:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **MultiSelection** - if set to _true_, allows for more than one item to be selected at the same time.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **ListBoxConfiguration** - the ListBox's ListBox[[Configuration]] object.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **TextConfiguration** - the ListBox's Text[[Configuration]] object.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **ScrollBarConfiguration** - the ListBox's ScrollBar[[Configuration]] object.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **SelectedItems** - the list of objects currently selected in the ListBox.

In order to set the items that can be selected in the ListBox, the method **SetItems(IEnumerable<object> items)** is available.