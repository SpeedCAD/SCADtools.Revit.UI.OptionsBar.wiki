Namespace: **SCADtools.Revit.UI.OptionsBar**

This class implements the standard tooltip.

### Example
The following example creates a ControlToolTip within a [Button](Button-Class).

**C#**
```c#
SCADtools.Revit.UI.Button button = new SCADtools.Revit.UI.Button()
{
    Label = "...",
    MarginLeft = 6,
    ControlToolTip = new SCADtools.Revit.UI.ToolTip()
    {
        ToolTipTitle = "Rebar Shape Browser",
        Description = "Launch/Close Rebar Shape Browser."
    }
};
```

### Constructors
| Name | Description |
|:-|:-|
| [ControlToolTip()](ControlToolTip-Class) | Initializes a new instance of the ControlToolTip class. |

### Properties
| Name | Description |
|:-|:-|
| [ToolTipTitle](ToolTipTitle-Property) | Gets or sets the description title that appears as a ToolTip for the item. |
| [Description](Description-Property) | Gets or sets the description that appears as a ToolTip for the item. |
| [ExpandedContent](ExpandedContent-Property) | Gets or sets the second-level content for the tooltip. |
| [ExpandedImage](ExpandedImage-Property) | Gets or sets the image to be displayed below the second-level content. |

### Syntax

**C#**
```c#
public ControlToolTip ControlToolTip { get; set; }
```

### Remarks

This is a simple data class to store the tooltip information. The default value is null.