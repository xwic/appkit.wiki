This page describes the different widgets and containers that you can place into an editor layout.

## UIElement

Any widget in a layout is extending the UIElement object, which means that they all share a set of common attributes you can add to an element.

Attributes:
* `id` - You can optionally specify an id for a widget, which allows extensions or script code to find the widget by the specified id
* `template`- A reference to a style template that should be inherited
* `style`- Custom styles for the widget. These styles will override those inherited by the template
* `hideWhen` - A JavaScript function or statement that is evaluated when attributes of the entity change. If the function returns true, the widgets visible property is set to false

## Composite

**Tag:** `composite`

A plain container that can host child controls and layout them given a specific rule set. Currently, all containers only support TableLayout, so that the `layout` attribute is actually ignored.

Attributes:
* `layout` - Currently ignored
* `cols`- Number of columns for the layout
* `colWidth` - Hint for the column width. Specify as a semicolon separated list, with the width in pixel for each column. Use -1 for autosize.

Styles:
* `padding`- The cell padding for the table

Sample:
```xml
   <composite cols="2" colWidth="150;-1" style="padding: 5">
     ..
   </composite>
```

## Group

**Tag:** `group`

A group is a container that surrounds the content with a border and an optional title. It extends the `composite` widget, so it inherits those attributes.

Additional Attributes:
* `title` - The title to display in the group (plain text).

Sample:
```xml
  <group title="General" layout="grid" cols="2" template="form" colWidth="150;-1">
    <label property="name"/>
    <text property = "name" template="field"/>
  </group>
```

## Label

**Tag:** `label`

Simply displays a text, either a static text or the name of a property if specified. The property is relative to the entity being edited and may address child entities.

Additional Attributes:
* `title` - The text to display
* `property` - The name of the property will be displayed, if no title is specified.

Sample:
```xml
    <label property="name"/>
    <label property="address.country"/>
    <label title="Some static text"/>
```

## Text

**Tag:** `text`

Creates a text input box field to input plain text. Can be single or multi line.

Additional Attributes:
* `property` - The name of the property that contains the data to be displayed/edited.
* `multiline`- Set to `true` to create a multiline input field. Default is `false`.
* `regExPattern` - Validation pattern - currently not supported.
* `readonly`- Create the field in forced read-only mode.

Sample:
```xml
    <text property="name"/>
    <text property="address.notes" multiline="true"/>
    <text property="notes" multiline="true" style="width: 600; height: 180"/>
```


## Picklist Combo

**Tag:** `plCombo`

Creates a Combo control with the picklist entries of the referenced property. The framework will determine the picklist to use based on the entity configuration. This means it only works if the entity configuration properly specifies the picklist ID used by the property.

Additional Attributes:
* `property` - The name of the property that contains the data to be displayed/edited.

Sample:
```xml
    <plCombo property="status"/>
```


## Picklist Radio

**Tag:** `plRadio`

Creates a RadioGroup control with the picklist entries of the referenced property. The framework will determine the picklist to use based on the entity configuration. This means it only works if the entity configuration properly specifies the picklist ID used by the property.

Additional Attributes:
* `property` - The name of the property that contains the data to be displayed/edited.
* `cols`- Can restrict the number of columns used by the RadioGroup control.

Sample:
```xml
    <plRadio property="status" cols="2"/>
```

## Picklist Checkbox Group

**Tag:** `plCheck`

Creates a CheckboxGroup control with the picklist entries of the referenced property. This can be used for properties of type `Set<IPicklistEntry>`. The framework will determine the picklist to use based on the entity configuration. This means it only works if the entity configuration properly specifies the picklist ID used by the property.

Additional Attributes:
* `property` - The name of the property that contains the data to be displayed/edited.
* `cols`- Can restrict the number of columns used by the CheckboxGroup control.

Sample:
```xml
    <plCheck property="type" cols="2"/>
```

## Numeric Input

**Tag:** `number`

Creates an input field to enter numeric values (NumericInputBox).

Additional Attributes:
* `property` - The name of the property that contains the data to be displayed/edited.
* `format`- Basic format settings that will also default number of decimal places, can be `long` or `double`.
* `decimalPoint` - Number of decimal points to display. Will override whatever it defaults to from the `format` setting
* `currencySymbol` - A currency symbol that is displayed along the number
* `currencySymbolPlacement` - On which side to display the currency symbol. Can be either `RIGHT` or `LEFT`

Sample:
```xml
    <number property = "annualRevenue" format="double" currencySymbolPlacement="LEFT" currencySymbol="&#36;"/>
```

## Date

**Tag:** `date`

Creates a field to display/edit a date, time or date and time value. The type of value is determined on the datetype setting of the property in the entity configuration. It can however be over-riden by specifying the mode on the element.

Additional Attributes:
* `property` - The name of the property that contains the data to be displayed/edited.
* `mode` - Optional: override the type of input field to generate. Can be ´TIME´ or ´DATETIME´.

Sample:
```xml
    <date property="startDate"/>
    <date property="received" mode="DATETIME"/>
```

## Custom Control

**Tag:** `custom`

Create a custom control using the specified extension id. Custom controls need to be registered as extensions to the editor, so that they can be referenced here. For this, a custom `de.xwic.appkit.webbase.editors.builders.Builder<T>` has to be implemented and registered to the extension point `entityEditorBuilder`.

Additional Attributes:
* `property` - The name of the property that contains the data to be displayed/edited.
* `extension` - The extension id of the custom control builder.

Sample:
```xml
    <custom extension="phoneDialInput" property="phone1" template="field"/>
```

## Entity Reference/Lookup

**Tag:** `entity`

Create a field that displays the title of a referenced entity and allows the user to select a different one. It creates a Lazy-Loading lookup field to search for an entry based on its ´defaultDisplayProperty´. 

Additional Attributes:
* `property` - The name of the property that contains the data to be displayed/edited.
* `extension` - The extension id of the custom control builder.

Sample:
```xml
    <entity property="customer"/>
```
