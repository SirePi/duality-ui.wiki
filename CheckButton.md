A CheckButton is a button that, when clicked, toggles the presence of a specific glyph, used to indicate if the checkbutton is _Checked_ or _(not)Checked_. **Derives from** [[Button]].

note: its behavior is is basically the same as the [[ToggleButton]], but it covers a slightly different niche in the UI world.

In addition to the Button's base properties and delegates, it also exposes:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Checked** - indicates if the CheckButton is currently in its Checked status or not.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **GlyphConfiguration** - the CheckButton's Glyph[[Configuration]] object.
* ![Delegate](https://github.com/SirePi/fatcow/raw/master/lightning.png) **OnCheckedChange(CheckButton checkButton, bool previousValue, bool newValue)** - an event that gets fired whenever the CheckButton's Checked property changes; i.e. going from true to true will not fire the event.