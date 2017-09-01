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

````xml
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

The generator itself is part of the `appkit-dev` module of the framework. If you have the AppKit code checked out from GitLab, you will have this module also in your workspace so that you can run the Generator from it.

What you need next is to create a folder where you place your model configuration and the settings for the Generator. An ideal place would be your model project, as you can then check-in the model configuration together with the rest of your model code into your source control system. So let's assume you create a folder `modeldef` in the root of your model project. Into this folder, add 3 files:

`akdev.properties` defines where the generated files should be placed in. The below configuration puts the files into the current folder. The long-term idea for the Generator is to write the files directly into your project/config folders, but as of right now it simply overrides most of the files, so its better to generate the files into some other folders and just copy into your project what you want:

````
# akdev.properties
# base configuration required by AppKitConsole to handle your project
root=.
src.foldername=src
config.folder=server/web_app/config
````

`log4j.properties` is used to initialize the logger. You can copy the one from the appkit-dev project (in folder test-config) if you do not have one handy.

Now the last file that you need is your model configuration. Let's name it `mymodule.model.xml` and add the very basics:
````xml
<model>
	<domain>MyModule</domain>
 	<project>MyModule-model</project>
 	<package>com.yourdomain.mymodule.model</package>
	
	<entities>
	</entities>
</model>
````

This is enough to get you started. Setup a run configuration or script to run the Generator:

* Project: `appkit-dev`
* Main class: `de.xwic.appkit.dev.cli.Launch`
* Working directory: Your `modeldef ` folder. If you create a script, run it from the modeldef folder
* Program arguments: `build mymodule.model.xml -all`

That´s it! You can now start to define your model and run the Generator as often as you like to see the output. Read the [Entity Generator Model Definition](Entity-Generator-Model-Definition) to learn about the details of what can be configured.

### Custom Java Headers
If you want to customize the headers in the generated Java files, you can place your own header template into your modeldef folder. Just add a subfolder `tpl` into your `modeldef` folder and add the file `java_header.vtl`. The content of the file will be added to each generated Java file right at the beginning of the file.
