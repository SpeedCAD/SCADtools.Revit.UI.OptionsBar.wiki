Shows itself in the native Revit options bar.

### Syntax

**C#**
```C#
public void Show(string title,
            double left = 0,
            DockStyle dockStyle = DockStyle.Single
)
```

### Parameters

**_title_**<br>
Type: System.String<br>
Options bar title.

**_left_**<br>
Type: System.Double<br>
The separation with some control that is to its left.

**_dockStyle_**<br>
Type: [SCADtools.Revit.UI.OptionsBar.DockStyle](Dock-Enumeration)<br>
The docking style of the custom options bar in relation to the native Revit options bar, specified as either 'Single' or 'Combined'.