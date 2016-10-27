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

The documentation is not yet complete, but you already find details about...

* [List Setup Configuration](List-Setup-Configuration)
* [Entity Editor Configuration](Entity-Editor-Configuration)
