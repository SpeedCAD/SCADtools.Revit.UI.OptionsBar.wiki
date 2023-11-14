### Description
Namespace: **SCADtools.Revit.UI**

This class is used to add an element that combines a **Label** with a **ComboBox** to the options bar.

### Example
The following example creates a LabelComboBox.

**C#**
```c#
List<ComboBoxItemText> comboBoxItemsText = new List<ComboBoxItemText>()
{
    new ComboBoxItemText() { ItemText = "8" },
    new ComboBoxItemText() { ItemText = "10" },
    new ComboBoxItemText() { ItemText = "12" },
    new ComboBoxItemText() { ItemText = "16" }
};
LabelComboBox labelComboBox = new LabelComboBox()
{
    Label = "Diameter:",
    ItemsText = comboBoxItemsText,
    MarginLeft = 10,
    ComboBoxWidth = 52,
    ControlToolTip = new ControlToolTip()
    {
        Title = "Bar Diameter",
        Content = "Specifies the bar diameter.",
    }
};
```

### Constructors
| Name | Description |
|:-|:-|
| [LabelComboBox()](LabelComboBox-Class) | Initializes a new instance of the LabelComboBox class. |

### Properties
| Name | Description |
|:-|:-|
| **ComboBoxControl** | Represents a native [ComboBox](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.combobox?view=windowsdesktop-7.0) class. |
| [ComboBoxWidth](ComboBoxWidth-Property) | Gets or sets the width of the ComboBox. |
| [ControlToolTip](ControlToolTip-Class) | This class implements the standard tooltip. |
| [ItemsText](ItemsText-Property) | Gets or sets a collection used to generate the content of the [LabelComboBox](LabelComboBox-class). |
| [Label](Label-Property) | The user-visible text on the Label. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |
| [ShowLabel](ShowLabel-Property) | Gets or sets the value indicating whether the label text is visible. |
| [SelectedIndex](SelectedIndex-Property) | Gets or sets the index of the first item in the current selection. |