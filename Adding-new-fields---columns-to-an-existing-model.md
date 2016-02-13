If you have previously created a model, you should add a new migration to add new fields / columns to it.

Run the following command to create a new migration:

``nodal g:migration ExistingModel``

This will create an empty migration, where you can manually add fields / columns, something like:

``this.addColumn("location", "city", "string")``

See also [#168](https://github.com/keithwhor/nodal/issues/168) as a feature request to add columns via the command line