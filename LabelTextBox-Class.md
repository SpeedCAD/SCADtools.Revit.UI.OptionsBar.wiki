### Description
Namespace: **SCADtools.Revit.UI**

This class is used to add an element that combines a **TextBox** with a **Label** to the options bar.

### Example
The following example creates a LabelTextBox.

**C#**
```c#
LabelTextBox labelTextBox = new LabelTextBox()
{
    Label = "Lock",
    MarginLeft = 10
};
```

### Constructors
| Name | Description |
|:-|:-|
| [LabelTextBox()](LabelTextBox-Class) | Initializes a new instance of the LabelTextBox class. |

### Properties
| Name | Description |
|:-|:-|
| **TextBoxControl** | Represents a native [CheckBox](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.textbox?view=windowsdesktop-7.0) class. |
| [ControlToolTip](ControlToolTip-Class) | This class implements the standard tooltip. |
| [Label](Label-Property) | The user-visible text on the Label. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |