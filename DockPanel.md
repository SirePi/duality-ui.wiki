The DockPanel layouts its child [[Controls|Control]] along its sides or in the center, according to each child's **Docking** property; loosely based upon  [Winform's Dock property](https://msdn.microsoft.com/en-us/library/system.windows.forms.control.dock(v=vs.110).aspx). **Derives from** [[ControlsContainer]].

### Dock
The **DockPanel.Dock** enumerator is used to set a Control's place and size inside a DockPanel. It allows the following values:
* **Center** - default value
* **Left**
* **Right**
* **Top**
* **Bottom**

This picture shows the areas taken by each docking location. The yellow part is the exclusive area, while the orange ones are taken by the first child Control that is added in the appropriate location.

![image](https://github.com/SirePi/duality-ui/raw/master/wiki/dockPanel-areas.png)

The child Controls's Position and Size property are automatically recalculated according to the following table, assuming that _FreeSpace (FS)_ starts out as a rectangle with its origin in the DockPanel's **ActualPosition**, and with size equals to the DockPanel's **ActualSize - Margin**.

| Docking | ActualPosition | ActualSize |
|:------- |:-------------- |:---------- |
| **Center** | _[FS.Left, FS.Top]_ | _[FS.Width, FS.Height]_ |
| **Left** | _[FS.Left, FS.Top]_ | _[Child.Width, FS.Height]_ |
| **Right** | _[FS.Right - Child.Width, FS.Top]_ | _[Child.Width, FS.Height]_ |
| **Top** | _[FS.Left, FS.Top]_ | _[FS.Width, Child.Height]_ |
| **Bottom** | _[FS.Left, FS.Bottom - Child.Height]_ | _[FS.Width, Child.Height]_ |

After each child Control has been added, the _FreeSpace_ available is recalculated; this means that the order in which the children are added to the DockPanel affects their layout. The only exception is for the Center-docked child (of which there should be only one - no checks are made to enforce it), which is added last, to take up the remaining space.

---

The following images show the results of adding the same children in different order:

**Yellow, Green**: Docking _Left_; **Red, Blue**: Docking _Bottom_

| _[Yellow, Red, Green, Blue]_ | _[Yellow, Green, Red, Blue]_ |
| --- | --- |
| ![image](https://github.com/SirePi/duality-ui/raw/master/wiki/dockPanel-example-1.png) | ![image](https://github.com/SirePi/duality-ui/raw/master/wiki/dockPanel-example-2.png) |

---

If the child Control's **StretchToFill** property is set to _false_, it will use both its **Size** dimensions, and will appear centered in the desired **Docking** slot, as shown in the following image for the **Red** block.

![image](https://github.com/SirePi/duality-ui/raw/master/wiki/dockPanel-example-3.png)