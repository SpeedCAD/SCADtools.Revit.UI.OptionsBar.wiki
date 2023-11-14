### Description
Namespace: **SCADtools.Revit.UI**

This class is used to add an element that combines a **Label** with a **TextBox** to the options bar.

### Example
The following example creates a LabelTextBox.

**C#**
```c#
LabelTextBox labelTextBox = new LabelTextBox()
{
    Label = "Spacing:",
    Text = "20",
    TextBoxWidth = 52,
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
| **TextBoxControl** | Represents a native [TextBox](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.textbox?view=windowsdesktop-7.0) class. |
| [TextBoxWidth](TextBoxWidth-Property) | Gets or sets the width of the TextBox. |
| [ControlToolTip](ControlToolTip-Class) | This class implements the standard tooltip. |
| [Label](Label-Property) | The user-visible text on the Label. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |
| [ShowLabel](ShowLabel-Property) | Gets or sets the value indicating whether the label text is visible. |
| [Text](Text-Property) | Gets or sets the text contents of the TextBox. |