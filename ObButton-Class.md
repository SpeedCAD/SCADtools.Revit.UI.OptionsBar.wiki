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
    ControlToolTip = new ControlToolTip()
    {
        Title = "Rebar Shape Browser",
        Content = "Launch/Close Rebar Shape Browser."
    }
};
```

### Constructors
| Name | Description |
|:-|:-|
| [ObButton()](Button-Class) | Initializes a new instance of the Button class. |
| [ObButton(string label)](Button-Class) | Initializes a new instance of the Button class. |

### Properties
| Name | Description |
|:-|:-|
| **ButtonControl** | Represents a native [Button](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.button?view=windowsdesktop-7.0) class. |
| [ControlToolTip](ControlToolTip-Class) | This class implements the standard tooltip. |
| [Label](Label-Property) | The user-visible text on the Button. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |