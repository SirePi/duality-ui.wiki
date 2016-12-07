A Skin is, simply put, a collection of [[Templates|Template]] put together with the goal of being possible to reuse the same [[Appearances|Appearance]] between different UIs.

There are three predefined Skins in the assembly, and although they are not the most beautiful or feature-ful around, they are good enough to be able to quickly prototype your interface. By default, the system will use the Dark skin, but you can switch them by setting the desired one before you start creating your controls, like so:

```csharp
Skin.DEFAULT = Skin.YAUI_DARK;
Skin.DEFAULT = Skin.YAUI_FATHOMS;
Skin.DEFAULT = Skin.YAUI_ROUNDED;
```

To define a Skin, you need to create a Template for each Control you want to support, for example:

```csharp
ContentRef<Font> fntOpenSans = ...;

ContentRef<Material> matControlBase = ...;
ContentRef<Material> matControlDull = ...;
ContentRef<Material> matControlHover = ...;
ContentRef<Material> matControlActive = ...;

Appearance baseAppearance = new Appearance()
{
  Border = new Border(3),
  Active = matControlBase,
  Disabled = matControlDull,
  Hover = matControlBase,
  Normal = matControlBase
};

ControlTemplate emptyTemplate = new ControlTemplate()
{
  Appearance = null
};
AddDefaultTemplate(typeof(Separator), emptyTemplate);
AddDefaultTemplate(typeof(ControlsContainer), emptyTemplate);
AddDefaultTemplate(typeof(CanvasPanel), emptyTemplate);
AddDefaultTemplate(typeof(DockPanel), emptyTemplate);
AddDefaultTemplate(typeof(GridPanel), emptyTemplate);
AddDefaultTemplate(typeof(StackPanel), emptyTemplate);

TextTemplate baseTemplate = new TextTemplate()
{
  Appearance = baseAppearance,
  MinSize = new Size(20),
  TextConfiguration = new TextConfiguration()
  {
    Alignment = Alignment.Left,
    Color = COLOR_ACCENT,
    Font = fntOpenSans,
    Margin = new Border(5)
  }
};
AddDefaultTemplate(typeof(TextBlock), baseTemplate);
```

You can see how the Dark default Skin is defined [here](https://github.com/SirePi/duality-ui/blob/master/SnowyPeak.Duality.Plugins.YAUI/DefaultSkins/Dark.cs)

## Other skins
Placeholder for future pre-cooked Skins.