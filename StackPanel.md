The StackPanel layouts its child [[Controls|Control]] in a vertical or horizontal stack, according to the StackPanel's **Direction** property. **Derives from** [[ControlsContainer]].

In addition to the ControlsContainer's base properties and delegates, it also exposes:
* ![Property](https://github.com/SirePi/fatcow/raw/master/wrench_orange.png) **Direction** - The direction in which the stack grows.

---

The child Controls's **Size** is extended in order to take all the available space that is not in the dimension that is currently the stacking direction; i.e. Controls in a _LeftToRight_ or _RightToLeft_ StackPanel will be stretched along the **Y**, or along the **X** for _UpToDown_ and _DownToUp_ stacks.

The following images display a _LeftToRight_ and _UpToDown_ stacks:

**Yellow, Green**: Docking _Left_; **Red, Blue**: Docking _Bottom_

| _LeftToRight_ | _UpToDown_ |
| --- | --- |
| ![image](https://github.com/SirePi/duality-ui/raw/master/wiki/stackPanel-example-1.png) | ![image](https://github.com/SirePi/duality-ui/raw/master/wiki/stackPanel-example-2.png) |

---

If the child Control's **StretchToFill** property is set to _false_, it will use both its **Size** dimensions, and will appear centered in the stack, as shown in the following image for the **Red** and **Green** blocks.

![image](https://github.com/SirePi/duality-ui/raw/master/wiki/stackPanel-example-3.png)