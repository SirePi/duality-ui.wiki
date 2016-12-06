A CompositeControl is a complex Control which is actually composed by a number of simpler sub-controls layout in a [[ControlsContainer]] (i.e. a [[ScrollBar]] is actually composed by three [[Buttons|Button]] and a [[CanvasPanel]] inside a [[DockPanel]]). Derives from [[Control]].

In addition to the Control's base properties and delegates, it also exposes:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Margin** - A [[Border]] object that defines the margin of the CompositeControl.