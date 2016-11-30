# TextBox
A TextBox is a control that accepts keyboard input and is used to input short strings such as names and similar. **Derives from** [[Control]]

In addition to the Control's base properties and delegates, it also exposes:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Text**  - the current value of the TextBox .
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **TextConfiguration** - the TextBox 's Text[[Configuration]] object.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **CaretSpeed** - the blinking speed, in seconds, of the caret.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **IsPassword** - if set to _true_, the characters displayed are substituted by asterisks.
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **MaxLenght** - the maximum lenght of the text that one can type inside the TextBox.