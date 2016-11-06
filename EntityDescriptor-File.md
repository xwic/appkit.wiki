Each entity that is managed by the framework is described in the EntityDescriptor. On top of what can be evaluated via reflection, it defines additional attributes that help the framework to manage the entity and build generic UI components. Take the list component (EntityTable) for example. If an entity has a property with a `Date` type, it would by default display date and time in the column. But if you want to display only the date, you can simply specify the datetype of the property to be `date` and thats it.

Here is an example of an Entity Descriptor file:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<entities>
  <entity class="de.xwic.sandbox.demoapp.model.entities.ICompany" autoLoadProperties="true">
    <title>${name}</title>
    <property name="name" maxLength="100" required="true" />
    <property name="customerSince" datetype="date" />
  </entity>
</entities>
```

