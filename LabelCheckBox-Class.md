### Description
Namespace: **SCADtools.Revit.UI.OptionsBar**

This class is used to add an element that combines a **Checkbox** with a **Label** to the options bar.

### Example
The following example creates a LabelCheckBox.

**C#**
```c#
LabelCheckBox labelCheckBox = new LabelCheckBox()
{
    Label = "Lock",
    MarginLeft = 10
};
```

### Constructors
| Name | Description |
|:-|:-|
| [LabelCheckBox()](LabelCheckBox-Class) | Initializes a new instance of the LabelCheckBox class. |

### Properties
| Name | Description |
|:-|:-|
| [Label](Label-Property) | The user-visible text on the Label. |
| [IsChecked](IsChecked-Property) | Gets or sets whether the CheckBox is checked. |
| [ControlToolTip](ControlToolTip-Class) | This class implements the standard tooltip. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |
| **CheckBoxControl** | Represents a native [CheckBox](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.combobox?view=windowsdesktop-7.0) class. |