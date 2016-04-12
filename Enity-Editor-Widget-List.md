This page describes the different widgets and containers that you can place into an editor layout.

## UIElement

Any widget in a layout is extending the UIElement object, which means that they all share a set of common attributes you can add to an element.

Attributes:
* `id` - You can optionally specify an id for a widget, which allows extensions or script code to find the widget by the specified id
* `template`- A reference to a style template that should be inherited
* `style`- Custom styles for the widget. These styles will override those inherited by the template
* `hideWhen` - A JavaScript function or statement that is evaluated when attributes of the entity change. If the function returns true, the widgets visible property is set to false

## Composite

Tag: `composite`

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

