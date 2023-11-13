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
| **LabelCheckBox()** | Initializes a new instance of the LabelCheckBox class. |

### Properties
| Name | Description |
|:-|:-|
| [Label](Label) | The user-visible text on the Label. |
| [IsChecked](IsChecked) | Gets or sets whether the CheckBox is checked. |
| [ToolTipTitle](ToolTipTitle) | Gets or sets the description title that appears as a ToolTip for the item. |
| [Description](Description) | Gets or sets the description that appears as a ToolTip for the item. |
| [LongDescription](LongDescription) | Gets or sets the long description that appears as a ToolTip for the item. |
| [ExpandedImage](ExpandedImage) | Gets or sets the image to be displayed below the second-level content. |
| [MarginLeft](MarginLeft) | Gets or sets the separation of the Control with some control that is to its left. |
| **CheckBoxControl** | Represents a native [CheckBox](https://learn.microsoft.com/en-us/dotnet/api/system.windows.controls.combobox?view=windowsdesktop-7.0) class. |