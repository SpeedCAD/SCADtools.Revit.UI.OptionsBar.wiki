### Description
Namespace: **SCADtools.Revit.UI.OptionsBar**

This class is used to add an element that combines a **Label** with a **ComboBox** to the options bar.

### Example
The following example creates a ObLabelComboBox.

**C#**
```c#
List<ComboBoxItemText> comboBoxItemsText = new List<ComboBoxItemText>()
{
    new ComboBoxItemText() { ItemText = "8" },
    new ComboBoxItemText() { ItemText = "10" },
    new ComboBoxItemText() { ItemText = "12" },
    new ComboBoxItemText() { ItemText = "16" }
};
ObLabelComboBox labelComboBox = new ObLabelComboBox("Diameter:")
{
    ItemsText = comboBoxItemsText,
    MarginLeft = 10,
    ControlWidth = 52,
    ObExpandedToolTip = new ObExpandedToolTip()
    {
        Title = "Bar Diameter",
        Content = "Specifies the bar diameter.",
    }
};
```

### Constructors
| Name | Description |
|:-|:-|
| [ObLabelComboBox()](ObLabelComboBox-Class) | Initializes a new instance of the ObLabelComboBox class. |
| [ObLabelComboBox(string label)](ObLabelComboBox-Class) | Initializes a new instance of the ObLabelComboBox class. |

### Properties
| Name | Description |
|:-|:-|
| [ControlWidth](ControlWidth-Property) | Gets or sets the width of the ComboBox. |
| [ObExpandedToolTip](ObExpandedToolTip-Class) | This class implements the standard tooltip. |
| [ItemsText](ItemsText-Property) | Gets or sets a collection used to generate the content of the [ObLabelComboBox](ObLabelComboBox-class). |
| [Label](Label-Property) | The user-visible text on the Label. |
| [MarginLeft](MarginLeft-Property) | Gets or sets the separation of the Control with some control that is to its left. |
| [ShowLabel](ShowLabel-Property) | Gets or sets the value indicating whether the label text is visible. |
| [SelectedIndex](SelectedIndex-Property) | Gets or sets the index of the selected item. |
| [SelectedItem](SelectedItem-Property) | Gets or sets the currently selected item. |