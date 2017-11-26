AppKit supports a generic way to extend the functionality of components, called Extensions, which are linked to Extension Points. An extension is registered in a file called `extensions.xml`, which must be placed into the default package (root src folder) of your project.

```xml
<config>
  <extensions>
    <extension extensionPointId="enityEditorExtension" id="myExtension"
         className="de.xwic.samples.editor.AppsEditorExtension" priority="0">
      <attribute key="forEntity">de.xwic.samples.model.entities.IApplication</attribute>
    </extension>
</config>
```

