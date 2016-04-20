There few useful editor extensions that allow to extend and customize standard property editor behavior:
* Custom entity actions in toolbar

Editor form can be extended with custom actions with reference to current toolbar. It's rendered as button in toolbar and custom
implementation need to extend de.xwic.appkit.webbase.editors.AbstractEntityEditorExtension abstract class.
This extension can add items directly to current toolbar and register as them as buttons.

The configuration sample can be used as:
```xml
<extension extensionPointId="enityEditorExtension" id="companyEditor"
			className="de.xwic.sandbox.demoapp.ui.editext.companies.CompanyEditorExtension"
			priority="0">
			<attribute key="forEntity">de.xwic.sandbox.demoapp.model.entities.ICompany</attribute>
</extension>
```
* Custom entity action 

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

* Entity editor form event listener

Entity editor form can provide few events like afterSave, entityLoaded, beforeSave, pagesCreated. Listener for those events can be extended via extension implementing de.xwic.appkit.webbase.editors.events.IEditorListenerFactory.

The configuration sample can be used as:
```xml
		<extension extensionPointId="editorListener" id="companyBeforeSaveListener"
			className="de.xwic.sandbox.demoapp.ui.editext.companies.CompanyBeforeSaveListenerExtension"
			priority="0">
			<attribute key="forEntity">de.xwic.sandbox.demoapp.model.entities.ICompany</attribute>
		</extension>
```


* Entity semantic validation

In order to perform Entity validation extension need to implement de.xwic.appkit.webbase.editors.IEditorValidatorListener interface and register it in entensions.xml by extention point name "editorValidator". Validation event contains validation result, entity model as source of event and type of validation (on save or on load). 

The configuration sample can be used as:
```xml
<extension extensionPointId="editorValidator" id="companyBeforeSaveValidator"
		className="de.xwic.sandbox.demoapp.ui.editext.companies.CompanyBeforeSaveValidatorExtension"
		priority="0">
		<attribute key="forEntity">de.xwic.sandbox.demoapp.model.entities.ICompany</attribute>
</extension>
```

