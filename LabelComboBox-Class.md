### Description
Namespace: **SCADtools.Revit.UI**

This class is used to add an element that combines a **ComboBox** with a **Label** to the options bar.

### Example
The following example creates a LabelComboBox.

**C#**
```c#
LabelComboBox labelComboBox = new LabelComboBox()
{
    Label = "Lock",
    MarginLeft = 10
};
```

### Constructors
| Name | Description |
|:-|:-|
| [LabelComboBox()](LabelComboBox-Class) | Initializes a new instance of the LabelComboBox class. |

### Properties
| Name | Description |
|:-|:-|
| [Label](Label-Property) | The user-visible text on the Label. |
| [ShowLabel](ShowLabel-Property) | Gets or sets whether the CheckBox is checked. |
| [ComboBoxWidth](ComboBoxWidth-Property) | Gets or sets whether the CheckBox is checked. |
| [ItemsText](ItemsText-Property) | Gets or sets whether the CheckBox is checked. |
| [SelectedIndex](SelectedIndex-Property) | Gets or sets whether the CheckBox is checked. |
| [ControlToolTip](ControlToolTip-Class) | This class implements the standard tooltip. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |
| **ComboBoxControl** | Represents a native [ComboBox](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.combobox?view=windowsdesktop-7.0) class. |