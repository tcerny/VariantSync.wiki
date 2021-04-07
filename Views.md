## `ResourceTree`, `ProjectTree`, `FeatureTree`


`ResourceTree`, `ProjectTree`, `FeatureTree` are all the same datastructure that stores info for these views.

The Trees receive patches, process these and store the provided info.  


`ITreeContentProvider` -> `ResourceChangesTreeContentProvider`, `SourceFocusTreeContentProvider`, `TargetFocusTreeContentProvider`

The views all have a `ITreeContentProvider` class. This is a necessary class that gets set by the `View` to provide the content
of the Trees to the view.


The `ResourceChanges` class also uses `ResourceChangesColumnLabelProvider` class.

This class processes the deltas from the `ResourceTree`. It then uses the information from inside the deltas to fill the info inside the columns,
in the ResourceChanges tab.


## FeatureContext

`Wizard`{ `WizardPage` }, 
`FeatureContextManager`{ `FeatureContextManagerPage` }, 
`FeatureContextWizard`{ `FeatureContextWizard` }, 
`FeatureContextHandler`

The FeatureContext view has two kinds of Wizards. 
The `FeatureContextWizard` is for editing, adding and removing `FeatureContext`.
The `FeatureContextManger` gives and overview of the existing `FeatureContext`.

A `Wizard` contains one or several pages of the type `WizardPage`.


## `PartAdapter`

`PartAdapter` for the editor. Creates and updates the `eclipse.Markers` of the current file of the editor



## Views

Views all implement the `IEventListener`.


