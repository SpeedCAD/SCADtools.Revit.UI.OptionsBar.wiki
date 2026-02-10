Shows itself in the native Revit options bar.

### Syntax

**C#**
```C#
public void Show(string title,
            double left = 0,
            Dock dock = Dock.Single
)
```

### Parameters

**_title_**<br>
Type: System.String<br>
An array of UIElement objects representing the controls to be displayed in the options bar.

**_left_**<br>
Type: System.Double<br>
The separation with some control that is to its left.

**_dock_**<br>
Type: [SCADtools.Revit.UI Dock](Dock-Enumeration)<br>
The docking style of the custom options bar in relation to the native Revit options bar, specified as either 'Single' or 'Combined'.