The DockPanel layouts its child [[Controls|Control]] along its sides, or in the center, according to each child's **Docking** property. **Derives from** [[ControlsContainer]].

### Dock
The **DockPanel.Dock** enumerator is used to set a Control's place and size inside a DockPanel. It allows the following values:
* **Center** - default value
* **Left**
* **Right**
* **Top**
* **Bottom**

The child Controls's Position and Size property are automatically recalculated according to the following table, assuming that FreeSpace starts out as a rectangle with its origin in the DockPanel's ActualPosition, and with size equals to the DockPanel's ActualSize - Margin.

| Docking | ActualPosition | ActualSize |
|:------- |:-------------- |:---------- |
| **Center** | [FreeSpace.Left, FreeSpace.Top] | [FreeSpace.Width, FreeSpace.Height] |
| **Left** | [FreeSpace.Left, FreeSpace.Top] | [Child.Width, FreeSpace.Height] |
| **Right** | [FreeSpace.Right - Child.Width, FreeSpace.Top] | [Child.Width, FreeSpace.Height] |
| **Top** | [FreeSpace.Left, FreeSpace.Top] | [FreeSpace.Width, Child.Height] |
| **Bottom** | [FreeSpace.Left, FreeSpace.Bottom - Child.Height] | [FreeSpace.Width, Child.Height] |

After each child Control has been added, the FreeSpace available is recalculated, so that the order in which the children are added to the DockPanel affects their layout. The only exception is for the Center-docked child (of which there should be only one - no checks are made to enforce it), which is added last, to take up the remaining space.