There few useful editor extensions that allow to extend and customize standard property editor behavior:
* Custom entity actions 

Editor form can be extended with custom actions for processing entity. It's rendered as button on form and custom
implementation need to implement de.xwic.appkit.webbase.actions.ICustomEntityActionCreator interface.
The configuration sample can be used as:
```xml
<extension extensionPointId="entityEditorActions" id="companyPreviewAction"
			className="de.xwic.sandbox.demoapp.ui.editext.companies.CompanyUrlActionExtension"
			priority="0">
			<attribute key="forEntity">de.xwic.sandbox.demoapp.model.entities.ICompany</attribute>
</extension>
```

* Entity form event listener

The configuration sample can be used as:
```xml
		<extension extensionPointId="editorListener" id="companyBeforeSaveListener"
			className="de.xwic.sandbox.demoapp.ui.editext.companies.CompanyBeforeSaveListenerExtension"
			priority="0">
			<attribute key="forEntity">de.xwic.sandbox.demoapp.model.entities.ICompany</attribute>
		</extension>
```


* Entity semantic validation

In order to perform Entity validation extension need to implement de.xwic.appkit.webbase.editors.IEditorValidatorListener interface and register it in entensions.xml by extention point name "editorValidator".
The configuration sample can be used as:
```xml
<extension extensionPointId="editorValidator" id="companyBeforeSaveValidator"
		className="de.xwic.sandbox.demoapp.ui.editext.companies.CompanyBeforeSaveValidatorExtension"
		priority="0">
		<attribute key="forEntity">de.xwic.sandbox.demoapp.model.entities.ICompany</attribute>
</extension>
```

