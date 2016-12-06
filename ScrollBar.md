**HorizontalScrollBar** and **VerticalScrollBar** derive from the common ScrollBar base class, and are virtually identical, except for the way the ScrollBar itself is built (horizontally in one case, vertically in the other). **Derives from** [[CompositeControl]].

In addition to the CompositeControl's base properties and delegates, it also exposes:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **MaxValue** - the maximum value that the ScrollBar can assume (defaults to _100_).
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **MinValue** - the minimum value that the ScrollBar can assume (defaults to _0_).
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Value** - the current value of the ScrollBar.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **ScrollBarConfiguration** - the ScrollBar's ScrollBar[[Configuration]] object.
* ![Delegate](https://github.com/SirePi/fatcow/raw/master/lightning.png) **ValueChangedEventHandler** - a handler that gets called whenever the ScrollBar's Value changes.