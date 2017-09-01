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