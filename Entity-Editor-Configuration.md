AppKit version 5.3 includes a new GenericEntityEditor, which is entirely based upon configuration. All that is required to use it, is to define an editor configuration for the specified entity. The framework will then open this editor, unless a custom editor is configured.

The editor configuration is an XML file that needs to be registered for the entity in the [product.setup.xml](Product-Configuration) file like this:

```xml

```