The CanvasPanel layouts its child [[Controls|Control]] in a grid, and requires that each child to define its own **Cell**. **Derives from** [[ControlsContainer]].

In addition to the ControlsContainer's base properties and delegates, it also exposes:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Columns** - A float array that is used to define the amount of columns available in the grid, and the percentage of the grid itself that is available for each single column; the sum of the elements in the array should be 1. For example, to have three columns, where the first and third one take 20% of the available space, and the second takes the 60%, you should set the array as _[0.2, 0.6, 0.2]_ (sum 1).
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Rows** - A float array that is used to define the amount of rows available in the grid, and the percentage of the grid itself that is available for each single row; the sum of the elements in the array should be 1.

### Cell
The **GridPanel.Cell** struct is used to set a Control's place and size inside a GridPanel. It exposes the following members:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Column** - the starting column's index (base 0, default _0_).
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Row** - the starting row's index (base 0, default _0_).
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **ColumnSpan** - how many columns will the Control fill (default 1).
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **RowSpan** - how many rows will the Control fill (default 1).

If the child Control's **StretchToFill** property is set to false, it will use both its **Size** dimensions, and will appear centered in the desired **Cell** slot.