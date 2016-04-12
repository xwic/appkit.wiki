AppKit version 5.3 includes a new GenericEntityEditor, which is entirely based upon configuration. All that is required to use it, is to define an editor configuration for the specified entity. The framework will then open this editor, unless a custom editor is configured.

The editor configuration is an XML file that needs to be registered for the entity in the [product.setup.xml](Product-Configuration) file like this:

```xml
 ...
      <entity class="de.xwic.demo.model.entities.IProduct" file="products/entities/product.xml">
        <list file="products/listsetup/product-list.xml" />
        <editor file="products/editors/product-editor.xml" /> <!-- The Editor Configuration -->
      </entity>
 ...
```

In the editor file, the layout of the editor is defined. The basic structure looks like this:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<editor xsi:noNamespaceSchemaLocation="editor.xsd" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance">
  <id>default</id>
  <entity>de.xwic.sandbox.demoapp.model.entities.ICompany</entity>
  <script><![CDATA[
    // your script goes here..
  ]]></script>

  <templates>
    <style id="field">
      padding: 5;
      width: 350;
    </style>
  </templates>

  <layout>
    <tab title="General">
      <composite layout="grid" cols="2" style="padding: 2">
        <label property="name"/>
        <text property="name" template="field"/>
      </composite>
    </tab>
  </layout>
</editor>
```

The layout of the editor - which fields are placed where etc. - is defined in the `layout` node. It must contain one or many `tab` elements, which may then contain further controls or composites. The layout is not defined by a VTL but through this configuration. At this point, only a TableLayout is supported with a specified number of columns. Any control placed into a container, will simply be rendered in the sequenced defined in the configuration. Containers may contain additional containers (nesting).

You can find a list of available widgets here: [Widget List](Entity-Editor-Widget-List)
