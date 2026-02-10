### Description
Namespace: **SCADtools.Revit.UI.OptionsBar**

This class is used to add an element that combines a **Label** with a **TextBox** to the options bar.

### Example
The following example creates a ObLabelTextBox.

**C#**
```c#
ObLabelTextBox labelTextBox = new ObLabelTextBox("Spacing", "20")
{
    ControlWidth = 52,
    MarginLeft = 10
};
```

### Constructors
| Name | Description |
|:-|:-|
| [ObLabelTextBox()](ObLabelTextBox-Class) | Initializes a new instance of the ObLabelTextBox class. |
| [ObLabelTextBox(string label)](ObLabelTextBox-Class) | Initializes a new instance of the ObLabelTextBox class. |
| [ObLabelTextBox(string label, string text)](ObLabelTextBox-Class) | Initializes a new instance of the ObLabelTextBox class. |

### Properties
| Name | Description |
|:-|:-|
| [ControlWidth](ControlWidth-Property) | Gets or sets the width of the TextBox. |
| [ObExpandedToolTip](ObExpandedToolTip-Class) | This class implements the standard tooltip. |
| [Label](Label-Property) | The user-visible text on the Label. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |
| [ShowLabel](ShowLabel-Property) | Gets or sets the value indicating whether the label text is visible. |
| [Text](Text-Property) | Gets or sets the text contents of the TextBox. |