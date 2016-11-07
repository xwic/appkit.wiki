In an AppKit based application, a lot of the behavior is managed through the so called product configuration. This is a collection of configuration files, which define things like entities, list profiles, editors or language dependent bundles.

The configuration is stored in the web-root of the web application in the subfolder `config`. A typical configuration looks like this:

```
web_root
  - config
    + common
    + core
    + products
    - product.setup.xml
```

The entry point to the configuration is the `product.setup.xml`, which references other configuration files. Here is a snippit how the file may look like:

```xml
<product>
  <id>XWIC_SANDBOX</id>
  <title>xWic Sandbox</title>
  <version>1.0.1.2</version>
  <languages default="en">
    <lang id="en" title="English" />
    <lang id="de" title="German" />
  </languages>

  <domain id="product">
    <entities>
      <entity class="de.xwic.demo.model.entities.IProduct" file="products/entities/product.xml">
        <list file="products/listsetup/product-list.xml" />
        <editor file="products/editors/product-editor.xml" />
      </entity>
      ... <!-- More entities get defined here -->
    </entities>
    <bundle basename="products/bundles/products.entities.resources"/>
  </domain>

  <properties>
    <property key="custom.property">SomeValue</property>
  </properties>
</product>

```

The configuration is loaded during startup and remains cached. If changes are made during runtime, the configuration needs to be reloaded. In the Java application, it is possible to access the configuration like this:

```java
  Setup setup = ConfigurationManager.getSetup();
  setup.getProperty("custom.property"); // returns SomeValue
```

# Structure

The configuration starts with the definition of the `<id>`, `<title>` and `<version>` of the product. The version number is used by remote clients to verify if they have the latest version of the configuration cached, so it should be updated with each build.

## Languages

The next part is the definition of the supported languages. Within the `<languages>` tag, each supported language should be listed in an `<lang>` tag. It is also advised to specify the default language, which will be used if a bundle entry is not found for a specified language.

## Domains

AppKit is based upon the idea of a modular system, therefore it groups entities, bundles and resources into domains. Domains may have dependencies on other domains for their model, but that is optional. Typically, each product has a common domain (`common.entities`) and at least one application specific domain.

A domain configures three things: Entities, Bundles and Resources.

### Entities

So here is a snippit how it looks like:
```xml
<entities>
  <entity class="de.xwic.demo.model.entities.ISimpleEntity"/>
  <entity class="de.xwic.demo.model.entities.IProduct" file="products/entities/product.xml">
    <list file="products/listsetup/product-list.xml" />
    <editor file="products/editors/product-editor.xml" />
    <editor file="products/editors/product-editor-simple.xml" />
  </entity>
</entities>
```

Each entity that is used in the application needs to be specified. In it's most simple way, you can just specify the class of the interface and that's it. In that case, the framework will discover the properties of the entities by itself. If however you want to specify additional details, you need to reference an extra file in the `file` attribute that contains the [EntityDescriptor](EntityDescriptor-File).

In addition, you can optionally specify for each entity [List Setup Configurations](List-Setup-Configuration) and [Editor Configurations](Entity-Editor-Configuration).

### Resources

A resource is simply a file, that is known to the configuration under an id and that can be accessed in the code. The file needs to be in the same directory or one of its sub-directories of the product configuration file itself. By specifying it in the product configuration, it becomes part of the entire configuration set and will therefore be copied by remote clients when they cache the configuration.

They are configured as child nodes of the `domain` tag like this:
```xml
<domain id="product">
    ...
    <resource id="myXlsTemplate" file="product/tpl/base-template.xlsx"/>
</domain>
```
In the code, you can read the file like this:

```java
Setup setup = ConfigurationManager.getSetup();
Domain domain = setup.getDomain("product");
Resource myResource = domain.getResource("myXlsTemplate");
URL location = myResource.getLocation();
InputStream in = location.openStream();
```

### Bundles

A Bundle is simply a file that specifies labels in different languages. You only specify the base name of the bundle, i.e. `<bundle basename="product/myentities"/>` and the system will then search for a bundle file in each language it knows about. So if you specified languages `en` and `de`, it will look for the following files:

* product/myentities_en.properties
* product/myentities_de.properties

So it automatically appends `_<lang_id>.properties` to the filename. If a default language is specified, you do not have to create a file for each language, only for the default language.

Bundles are being used by the framework to display labels etc. in generic components. While you can specify any key value that you like, the framework defines some standard names for entities and their attributes. The classname of the entity is the name of the entity itself. The classname + the property name is the name of the property. For example:

```
de.xwic.sandbox.demoapp.model.entities.IContact=Contact
de.xwic.sandbox.demoapp.model.entities.IContact.title=Title
```

## Properties

It is possible to specify simple key:value properties in the configuration under the `<properties>` tag. For example:
```xml
  <properties>
    <property key="custom.property">SomeValue</property>
  </properties>
```
The values are read with the `setup.getProperty("key")` method.

***

See More:

* [Entity Descriptor](EntityDescriptor-File)
* [List Setup Configuration](List-Setup-Configuration)
* [Entity Editor Configuration](Entity-Editor-Configuration)
