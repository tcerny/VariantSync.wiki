VariantSync documentation:

The documentation differentiates between the main datastructure, the view, events and interfaces (so far). The rest is blue.

![legend of documentation pictures](images/legende.PNG)



# Main datastructure

`VariantSyncPlugin` is the activator class for the Eclipse Plugin (extends `AbstractUIPlugin`). It is a central class, that provides access to the
main datastructure (seen below), Eclipse UI elements and propagates events. More info in `VariantSyncPlugin` page.
The `ConfigurationProjectManager` creates and stores `ConfigurationProjects`.
A `ConfigurationProject` represents a current Workspace it has a single `IFeatureProject` and multiple `IProjects`. Representing the a FeatureIDEProject and the mutiple product variants.
A `ConfigurationProject` has three important classes for storage ( `MappingManager`, `PatchesManager`, `FeatureContextManager`).
The `MappingManager` stores changes that have been applied to the files of a project variant. This information is important for creating and keeping track of the Eclipse Markers inside of the editor. `SourceFile` stores `CodeMappings` for a single file.  A `CodeMappings` stores the lines of code affected and `AMarkerInformation`. `AMarkerInformation` stores the Information needed for representing a Eclipse Marker.
`FeatureContextManager` is responsible for keeping track of `FeatureContexts`.   `FeatureContexts` store the names features from the FeatureIDEProject and the corrsponding Highlighter Color chosen in the FeatureContextWizard. 


The main_datastructure stores information as follows.
Mapppings of markers are stored inside the `SourceFile`, which collects all the mapping for a single file. The `MappingManager` stores these `SourceFile` per `ConfigurationProject`, which represents a ..... The `PatchesManager` stores Patches per session, for a `ConfigurationProject`. The `FeatureContextManager` stores information related to the `FeatureContext`, like for example the currently selected `FeatureContext`, also for a single `ConfigurationProject`. `ConfigurationProjectManager` stores all `ConfigurationProject`. `VariantSyncPlugin` is the activator class for the Eclipse Plugin (extends `AbstractUIPlugin`). It stores the `ConfigurationProjectManager` and propagates Events throughout the Plugin.

`FeatureContextManager` stores `FeatureContext`. `PatchesManager` stores Patches. 
![the main datastructure stores state about features, changes and markers per project.](images/mainStructure.PNG) 





# Changes Propagation
The following graph demonstrates the propagation of changes inside a product variant. This graph focuses on how Markers are created.
![the propagation of changes troughout the project, if a file gets edited.](images/changePropagation.PNG)

Markers also get created manually inside of DynamicContextPopupItems.

# Patches Propagation
The following graph demonstrates the propagation of changes inside a product variant. This graph focuses on how patches get created and moved to the view.
![describes the propagation of a patch throughout the project](images/patchPropagation.PNG)



Wichtige Fuktionen:
...


Event system 


Sychnronization


VariantSync Plugin






