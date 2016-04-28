It is possible to extend the behavior of the Generic Entity Editor by creating extensions. There are several extension points available, that can be used.

## EntityEditorExtension

This is the most generic way to add extensions to the editor, as the extension is initialized when an editor instance is created, allowing the extension to manipulate the editor or to listen to specific events. The other extensions described further below are much more specific.

Implementation need to implement the `de.xwic.appkit.webbase.editors.IEntityEditorExtension` interface. A convenience abstract class `AbstractEntityEditorExtension` is also available.

The configuration sample can be used as:
```xml
<extension extensionPointId="enityEditorExtension" id="companyEditor"
			className="de.xwic.sandbox.demoapp.ui.editext.companies.CompanyEditorExtension"
			priority="0">
			<attribute key="forEntity">de.xwic.sandbox.demoapp.model.entities.ICompany</attribute>
</extension>
```
## Custom entity action 

Editor form can be extended with custom actions for processing entity. It's rendered as button on form and custom
implementation need to implement de.xwic.appkit.webbase.actions.ICustomEntityActionCreator interface.
This extension will create instance de.xwic.appkit.webbase.actions.IEntityAction and register buttons on it.

The configuration sample can be used as:
```xml
<extension extensionPointId="entityEditorActions" id="companyPreviewAction"
			className="de.xwic.sandbox.demoapp.ui.editext.companies.CompanyUrlActionExtension"
			priority="0">
			<attribute key="forEntity">de.xwic.sandbox.demoapp.model.entities.ICompany</attribute>
</extension>
```

## Entity editor form event listener

Entity editor form can provide few events like afterSave, entityLoaded, beforeSave, pagesCreated. Listener for those events can be extended via extension implementing de.xwic.appkit.webbase.editors.events.IEditorListenerFactory.

The configuration sample can be used as:
```xml
		<extension extensionPointId="editorListener" id="companyBeforeSaveListener"
			className="de.xwic.sandbox.demoapp.ui.editext.companies.CompanyBeforeSaveListenerExtension"
			priority="0">
			<attribute key="forEntity">de.xwic.sandbox.demoapp.model.entities.ICompany</attribute>
		</extension>
```


## Entity semantic validation

In order to perform Entity validation extension need to implement de.xwic.appkit.webbase.editors.IEditorValidatorListener interface and register it in entensions.xml by extention point name "editorValidator". Validation event contains validation result, entity model as source of event and type of validation (on save or on load). 

The configuration sample can be used as:
```xml
<extension extensionPointId="editorValidator" id="companyBeforeSaveValidator"
		className="de.xwic.sandbox.demoapp.ui.editext.companies.CompanyBeforeSaveValidatorExtension"
		priority="0">
		<attribute key="forEntity">de.xwic.sandbox.demoapp.model.entities.ICompany</attribute>
</extension>
```

