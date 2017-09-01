Creating a new entity, new module or whole new application can be cumbersome if you have to create a lot of entities. You need to create the entity class files, the DAOs and a bunch of configuration files to make the framework know all the details to build those nice lists, editors and other out-of-the-box components.

The Entity Generator is a way to create all of those files from a single XML file, that defines the data model of your module. While this is a great way to start with a new module, it can also be used to continue to update your data model as you progress in your development. You can add new entities or update existing ones along your way.

Here is what it can create for you:

* Entity Interface Class
* Entity Implementation Class
* Hibernate Mapping File (.hbm.xml)
* DAO Interface Class
* DAO Implementation Class
* ModelConfig Class for the entire Data Model
* Bundle file for property titles
* Editor configuration
* List configuration
* Entity descriptor
* Product Setup (partial)

The generator is following the best-practice guides when creating those files, like adding constants for picklist entries. Here is an example of such a model config file the generator uses:

````
<model>
	<domain>demo</domain>
 	<project>demo-model</project>
 	<package>de.xwic.appkit.demo.model</package>
	
	<entities>
		<entity name="Customer" defaultDisplayProperty="name">
			<property name="name" type="String" length="200" required="true"/>
			<property name="category" type="IPicklistEntry" picklistId="Customer.Category">
				<picklistEntry key="green" defaultTitle="Green"/>
				<picklistEntry key="blue" defaultTitle="Blue"/>
			</property>
		</entity>
	</entities>
</model>
````

Note that in this example, only a few details are specified. Things like the column or table name is build by the generator from the entity name. If you don't like these default though, you can specify your own names of course. But more details on this in the detailed description.

# Setup the Generator

