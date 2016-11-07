Each entity that is managed by the framework is described in the EntityDescriptor. On top of what can be evaluated via reflection, it defines additional attributes that help the framework to manage the entity and build generic UI components. Take the list component (EntityTable) for example. If an entity has a property with a `Date` type, it would by default display date and time in the column. But if you want to display only the date, you can simply specify the datetype of the property to be `date` and thats it.

Here is an example of an Entity Descriptor file:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<entities>
  <entity class="de.xwic.sandbox.demoapp.model.entities.ICompany" autoLoadProperties="true">
    <title>${name}</title>
    <property name="name" maxLength="100" required="true" />
    <property name="customerSince" datetype="date" />
    <property name="bizCategory" picklistId="company.bizCategory" required="true">
      <picklistentry key="car" index="10">
        <name lang="en">Cars</name>
        <name lang="de">Autos</name>
      </picklistentry>
      <picklistentry key="finance" index="20">
        <name lang="en">Finance</name>
        <name lang="de">Finanzen</name>
      </picklistentry>
    </property>
  </entity>
</entities>
```

## Entity

The root node of the XML is `<entities>`, which must have only *one* `<entity>` node. The `<entity>` node has the following attributes:

* `class` - The classname of the entity, which actually the primary interface. This is required.
* `autoLoadProperties` - Optional, defaults to false. The framework will discover the properties on the entity class via reflection if this is set to `true`.
* `hidden` - Set to true if the entity should be hidden from users/administrators in admin UIs etc. Defaults to false.
* `history` - Set to true if changes should be tracked in a history. Will only work if the entity and DAO also supports this. 
* `replicationOrder`- Hint in which order the entities should be replicated.
* `defaultDisplayProperty` - Specifies which property should be best used to represent the entity. This is used by the EntityTable viewer to determine which property to sort/search by if an entity is referenced in a column profile without specifying a specific property.

The `<entity>` node may contain a `title` and `property` nodes.

## Title

Certain components like the Entity Selector need to display a text representing the entity. They use the method `buildTitle(..)` on the entities DAO. To customize the result, you can either override this method in the DAO or simply specify a title pattern in the entity descriptor. The pattern is a string that contains property references like this:

`${lastname}, ${firstname}`

You can also walk down referenced objects by separating the properties with a dot:

`${customer.name}`

Note that merging the template with the object can be a costly operation if i.e. other objects need to be loaded as the template parser walks down the path. Therefore it is not advised to use it in like EntityTable where this may called 500 times.

## Property

Each property of the entity can be defined with additional attributes:

* `name` - The Java Bean conform name of the property
* `maxLength` - The maximum number of characters allowed
* `required` - Set to `true` if it is mandatory for users to enter a value into that field
* `lazy` - Set to `true` if a reference to another entity can be loaded only if it is accessed. Applies only to proxies managed by the framework, not the ORM layer (i.e. Hibernate).
* `hidden` - Set to `true` to hide the property from users, i.e. in Column Selectors or admin functions
* `onRefDelete` - Specify the policy the framework should apply if the entity referenced by this property is deleted (soft delete). Can be either `deny` (Do not allow the other object to be deleted),  `delete` (Also delete this object), `clear` (set the property to `null`, effectively removing the reference) or `ignore`. 
* `datetype` - How to display/edit a property with type `java.util.Date`. Possible values are: `date`, `datetime`, `time`
* `picklistId` - The id of the picklist to be used for this property (applies only to IPicklistEntry type properties)

## Default Picklist Entries

Some Picklists are being managed by an administrator with custom values, others are used for more internal use such as a project status. In the later case, it is important that each PicklistEntry exists in the database that is expected by the application. Therefore it is possible to configure default picklist entries directly in the EntityDescriptor. Those defined here will be created by the installer during an update. In the example at the top of the page you see how this is done.

Note that the installer will not *remove* any picklist entries that are not specified in here. It will only create those that do not exist yet.