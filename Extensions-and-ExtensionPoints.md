AppKit supports a generic way to extend the functionality of components, called Extensions, which are linked to Extension Points. This allows a late binding of components that get discovered at runtime. 

The central element is the `ExtensionRegistry`, which discovers all available extensions and extension points at application startup. It simply searches for all `extensions.xml` files in the classpath. 

This way, a module can be "plugged" into another module by simply adding it to the classpath.

## Extensions

An Extension is basically an object that is instantiated by the ExtensionRegistry when requested. The class of this object usually needs to implement a specific interface, which is part of the contract between the Extension and the Extension Point. The framework does not request a special interface. It only needs a class with a default constructor so that the `ExtensionRegistry` can instantiate it. 

Each Extension is registered in a file called `extensions.xml`, which must be placed into the default package (root src folder) of your project and looks like the below:

```xml
<config>
  <extensions>
    <extension extensionPointId="MyExtensionPoint" id="myExtension"
         className="de.xwic.samples.editor.AppsEditorExtension" priority="0">
      <attribute key="forEntity">de.xwic.samples.model.entities.IApplication</attribute>
    </extension>
  </extensions>
</config>
```

The component that wants to use an extension can instantiate one like the below:
```java
public final static String EP_ID = "MyExtensionPoint";
//..
List<IExtension> extensions = ExtensionRegistry.getInstance().getExtensions(EP_ID);
for (IExtension ext : extensions) {
    String someAttribute = ex.getAttribute("forEntity");
    IMyExtension myExtension = (IMyExtension)ex.createExtensionObject();  // create a new instance
    myExtension.doSomething();
}

```

Extensions can also define custom attributes that can be use to allow for further configuration of the Extension. In the above example, these are specified with the `attribute` node in the `extensions.xml` file.

## Create your own Extension Point

Even though this step is optional, it is recommended to document your ExtensionPoint with a brief documentation in the extensions.xml file of your module. This allows other developers to better discover available ExtensionPoints, i.e. with the ConfigDump system documentation.

Here is how you specify ExtensionPoints in your `extensions.xml` file:

```xml
<config>
  <extensionPoints>
    <extensionPoint id="enityEditorExtension">
    	<description>Provides the ability to extend the generic entity editor with behavior. Extensions must implement
    	de.xwic.appkit.webbase.editors.IEntityEditorExtension (or AbstractEntityEditorExtension). Use the attribute 'forEntity'
    	to specify which editor(s) this extension should be created for.</description>
    	<link>https://github.com/xwic/appkit/wiki/Entity-Editor-Extensions</link>
    </extensionPoint>
  </extensionPoints>
</config>
```