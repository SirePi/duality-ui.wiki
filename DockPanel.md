The DockPanel layouts its child [[Controls|Control]] along its sides, or in the center, according to each child's **Docking** property. **Derives from** [[ControlsContainer]].

### Dock
The **DockPanel.Dock** enumerator is used to set a Control's place and size inside a DockPanel. It allows the following values:
* **Center** - default value
* **Left**
* **Right**
* **Top**
* **Bottom**

The child Controls's Position and Size property are automatically recalculated according to the following table, assuming that _FreeSpace _starts out as a rectangle with its origin in the DockPanel's **ActualPosition**, and with size equals to the DockPanel's **ActualSize - Margin**.

| Docking | ActualPosition | ActualSize |
|:------- |:-------------- |:---------- |
| **Center** | _[FreeSpace.Left, FreeSpace.Top]_ | _[FreeSpace.Width, FreeSpace.Height]_ |
| **Left** | _[FreeSpace.Left, FreeSpace.Top]_ | _[Child.Width, FreeSpace.Height]_ |
| **Right** | _[FreeSpace.Right - Child.Width, FreeSpace.Top]_ | _[Child.Width, FreeSpace.Height]_ |
| **Top** | _[FreeSpace.Left, FreeSpace.Top]_ | _[FreeSpace.Width, Child.Height]_ |
| **Bottom** | _[FreeSpace.Left, FreeSpace.Bottom - Child.Height]_ | _[FreeSpace.Width, Child.Height]_ |

After each child Control has been added, the _FreeSpace_ available is recalculated, so that the order in which the children are added to the DockPanel affects their layout. The only exception is for the Center-docked child (of which there should be only one - no checks are made to enforce it), which is added last, to take up the remaining space.