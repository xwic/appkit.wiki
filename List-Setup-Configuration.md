AppKit provides a powerful table viewer to display entities in a tabular fashion. You can define for each entity one or more list setups, which define the content that is displayed. You can specify:

* Available columns
* Default-order of columns
* Default visibility of columns
* Default width of columns
* Custom titles
* Custom label providers
* Available default actions

Each list setup that you define is configured in it's own XML file. It is recommended to store the file in the following structure:

```
  config
    + <domain>
       + <listsetup>
          + <entityname>-<listid>.xml
```

So for example: config/customer/listsetup/Company-default.xml

The list setup needs to be specified in the product.setup.xml so that the framework knows about it:

    <entity class="de.xwic.sandbox.demoapp.model.entities.ICompany" file="demoapp/entities/Company.xml">
        <list file="demoapp/listsetup/company-default.xml" />
    </entity>


Example Content:

    <?xml version="1.0" encoding="iso-8859-1"?>
    <table type="de.xwic.sandbox.demoapp.model.entities.ICompany" id="default">

        <action>CREATE</action>
        <action>EDIT</action>
        <action>DELETE</action>
        
        <column id="name" default="1" width="300"/>
        <column id="type" default="1" width="130"/>
        <column id="relationship" default="1" width="180"/>
        <column id="segment" default="1" width="120"/>

    </table>

## Table Configuration

In the `<table>` tag, you need to specify the fully qualified entity name in `type` and an id. The id should be `default` if you have just one list. If you want to configure more than one, you can enter a custom name that you later reference when creating the EntityTable control with its configuration.

If you are using multiple list setups per entity, you can extend an existing list using the `extends` attribute on the `<table/>` element. You simply specify the id of the listview you want to extend. This way you can create a base list with common columns and then just create list profiles for specific use-cases.

### Actions

The EntityListView will generate some standard action buttons in the toolbar if you specify them here. This covers the most common use cases. Available actions are CREATE, EDIT and DELETE.

### Columns

All columns that should be available to the user need to be specified here. The order in which they appear in the file defines the default order in which they appear to the user.

The EntityListView is allowing the user to customize the view to his needs and store those as custom view profiles. This means that the configuration in the list setup will only be used when the users enters the view for the first time. The visible columns, their order and their width is then copied from the list view into a user specific configuration. Therefore certain changes to the list setup will not have effect to users that have already visited a view once. This said, if a column is removed or added from the listsetup, it will also be added or removed from the users view profile.

Each column is configured in a single <column/> tag, which allows for the following attributes:

`id`

The property of the object to display. This is relative to the entity specified in the table type. This can be a direct property or follow down a path of entities, such as `salesRep.area.name`.

Note that each id needs to be unique, so you cannot display the same property twice. If you need a custom column that is not related to a specific property, you can add a `#` character in front followed by your custom id.

`default`

Defines if the column should be visible by default to the user. 1 means visible, 0 means hidden by default.

`width`

The default width of the column in pixel.

`labelProvider`

You can specify a custom label provider implementation, that will be used to render the content in this column. See Custom Label Provider for more details.

`title`

You can specify a custom title for the column. By default, the EntityTable will use the name of the referenced property by default. If this is not meaningful enough or you use a custom column, you can specify your own title here. The title is a key for a bundle string.