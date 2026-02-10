Namespace: **SCADtools.Revit.UI.OptionsBar**

This class implements the standard tooltip.

### Example
The following example creates a ObExpandedToolTip within a Button.

**C#**
```c#
//Initialize button
SCADtools.Revit.UI.Button button = new SCADtools.Revit.UI.Button()
{
    Label = "...",
    MarginLeft = 6,
    ObExpandedToolTip = new ObExpandedToolTip()
    {
        Title = "Rebar Shape Browser",
        Content = "Launch/Close Rebar Shape Browser."
    }
};
//Create click event
button.ButtonControl.Click += ButtonControl_Click;
```

### Constructors
| Name | Description |
|:-|:-|
| [ObExpandedToolTip()](ObExpandedToolTip-Class) | Initializes a new instance of the ObExpandedToolTip class. |

### Properties
| Name | Description |
|:-|:-|
| [Title](Title-Property) | Gets or sets the description title that appears as a ToolTip for the item. |
| [Content](Content-Property) | Gets or sets the content string displayed in the tooltip. |
| [ExpandedContent](ExpandedContent-Property) | Gets or sets the second-level content for the tooltip. |
| [ExpandedImage](ExpandedImage-Property) | Gets or sets the image to be displayed below the second-level content. |

### Syntax

**C#**
```c#
public ControlToolTip ControlToolTip { get; set; }
```

### Remarks

This is a simple data class to store the tooltip information. The default value is null.