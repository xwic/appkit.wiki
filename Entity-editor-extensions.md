There few useful editor extensions that allow to extend and customize standard property editor behavior:
* Entity semantic validation

In order to perform Entity validation extension need to implement de.xwic.appkit.webbase.editors.IEditorValidator interface and register it in entensions.xml  by extention point name "editorValidator".
This extension point can be used for just "on load" or just "on save" validation (by default both valudated).
This can be configured using mode attribute in extension configuration.
The configuration sample can be used as:
```xml
<extension extensionPointId="editorValidator" id="companyBeforeSaveValidator"
		className="de.xwic.sandbox.demoapp.ui.editext.companies.CompanyBeforeSaveValidatorExtension"
		priority="0">
		<attribute key="forEntity">de.xwic.sandbox.demoapp.model.entities.ICompany</attribute>
		<attribute key="mode">onLoad</attribute>
</extension>
```