**Setup the workspace**

 * Import required resources (Maven?)
 * Copy standard folder structure

**My first page**

 * Frontend
    * Create an xwic page and an Application
    * Create a Module and Submodule
    * Create an InnerPage and a View
    * Create a custom control
    * Add actions to the page
 * Backend
    * Create entities
      * Interface
      * Implementation
      * DAO interface
      * DAO implementation
      * hibernate.cfg.xml
      * Entity descriptor
      * product.setup.xml (n    * list XML file yet, only the descriptor)
      * Column titles in entity bundle
    * Run installer module
    * Store in the DB information coming from the frontend
    * Using UseCases
 * Miscellaneous
    * Add security to your page (hide a certain field behind a scope)
    * Add radio buttons or checkboxes on the form which show/hide certain controls
      * Using the setVisible method of the controls
      * Using a flag on the form class and a getter used in the VTL

**My first list view**

 * Create a new Module and Submodule
 * Create an EntityListView for your entity
    * Add the list XML descriptor
    * Add New, Edit, Delete actions
 * Transform your editor into an extension to be used with the EntityListView
 * Custom actions in the DAO
    * Create
    * Delete

**Advanced UI**

 * Tab Panel with lazy loading
 * Wizard
 * Pop-up window
    * Explain the DialogContent
    * How to create an inner container and layout it with a VTL file
 * Editor Generator

**Advanced Backend**

 * Entity Generator