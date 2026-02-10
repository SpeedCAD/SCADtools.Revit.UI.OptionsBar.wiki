### Description
Namespace: **SCADtools.Revit.UI.OptionsBar**

This class is used to add a **Button** to the options bar.

### Example
The following example creates a Button.

**C#**
```c#
ObButton button = new ObButton()
{
    Label = "...",
    MarginLeft = 6,
    ObExpandedToolTip = new ObExpandedToolTip()
    {
        Title = "Rebar Shape Browser",
        Content = "Launch/Close Rebar Shape Browser."
    }
};
```

### Constructors
| Name | Description |
|:-|:-|
| [ObButton()](ObButton-Class) | Initializes a new instance of the Button class. |
| [ObButton(string label)](ObButton-Class) | Initializes a new instance of the Button class. |

### Properties
| Name | Description |
|:-|:-|
| [ObExpandedToolTip](ObExpandedToolTip-Class) | This class implements the standard tooltip. |
| [Label](Label-Property) | The user-visible text on the Button. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |