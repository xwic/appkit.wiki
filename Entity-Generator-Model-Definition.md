This section describes how you can specify an entity in the model definition file of the [Entity Generator](Entity-Generator).

Structure:
````xml
<model>
	<domain>demo</domain>
 	<project>demo-model</project>
 	<package>de.xwic.appkit.demo.model</package>
	
	<entities>
		<entity name="Entity1">
			<property .../>
		</entity>
		<entity name="Entity2">
			...
		</entity>
	</entities>
</model>
````

* `domain` - The ID of your domain as it is configured in the product.setup.xml
* `project` - The folder name of your project. The java files are created under this folder name in the defined output root
* `package` - The package name for your project. The generator will add sub-packages accordingly, like dao, entities etc.
* `entities` - The node for all the defined entities in the model.

## Entity Definition

````xml
    <entity name="BasicConfig"> 
        <property name="someCount" type="int"/>
    </entity>

    <entity name="ComplexConfig" 
            defaultDisplayProperty="name" 
            description="A really complex thing this thing" 
            idColumn="COMPLEX_CONFIG_ID"
            table="CUSTOM_TABLE_NAME">
        <property name="name" type="String" length="255" required="true" column="MY_NAME"/>
        <property name="someConfig" type="BasicConfig" lazy="false" required="true"/>
        <property name="type" type="IPicklistEntry" picklistId="MyPicklistId" multivalue="true">
            <picklistEntry key="package" defaultTitle="Package (On-Prem)" order="10"/>
            <picklistEntry key="saas" defaultTitle="Package (SaaS)" order="20"/>
            <picklistEntry key="custom" defaultTitle="Custom (On-Prem)" order="30"/>
        </property>
    </entity>
````

### entity

* `name` - the name of the entity in a Java conform fashion. Mandatory attribute
* `defaultDisplayProperty` - You can configure a single property from the Entity to be used to display the name when the Entity should be represented in human readable format. This property is also used for sorting and searching if it is referenced as Entity in a list profile. So it's always good to specify it where possible
* `description` - The description will be placed in the JavaDoc of the entity classes
* `idColumn` - The name of the entities primary key column in the database. Defaults to _TABLENAME_ + _ID
* `table` - The database table name for the entity. Defaults to a database style name of the entity name if not specified

### property

* `name` - the name of the property in Java conform property fashion. Mandatory attribute
* `type` - the type of the property. Any value that is not recognized is treated as another entity in the same module/package. Special values are:
    * int, double, long, boolean, float
    * String, Integer, Double, Boolean, Date, BigNumber, Float
    * Mitarbeiter
    * IPicklistEntry
* `required` (`true`|`false`) - marks the property as required in the configuration, so that the editor will show an error if no value is filled in
* `lazy` (`true`|`false`) - Relevant for entity references in the Hibernate mapping configuration. This value is true by default. If set to false, Hibernate is advised to 