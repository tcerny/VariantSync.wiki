![the main datastructure stores state about features, changes and markers per project.](images/mainStructure.PNG)VariantSync documentation:

The documentation differentiates between the main datastructure, the view, events and interfaces (so far). The rest is blue.

![legend of documentation pictures](https://github.com/tcerny/VariantSync/blob/issue-52/doc/pictures/legende.PNG)



# Main datastructure
The main_datastructure stores information as follows.
Mapppings of markers are stored inside the SourceFile, which collects all the mapping for a single file. The MappingManager stores these SourceFiles per ConfigurationProject, which represents a ..... The PatchesManager stores Patches per session, for a ConfigurationProject. The FeatureContextManager stores information related to the FeatureContext, like for example the currently selected FeatureContext, also for a single ConfigurationProject. ConfigurationProjectManager stores all ConfigurationProjects. VariantSyncPlugin is the activator class for the Eclipse Plugin (extends AbstractUIPlugin). It stores the ConfigurationProjectManager and propagates Events throughout the Plugin.

FeatureContextManager stores FeatureContext. PatchesManager stores Patches. 
![the main datastructure stores state about features, changes and markers per project.](images/mainStructure.PNG) 

ConfigurationProject:

-contains an IFeatureProject, which represents the currently selected Variant/Config e.g. "NotePadA.config"

-contains a List of IProjects, which are all Projectsvariants in the workspace.

The ConfigurationProjectManager 



# Changes Propagation
The following graph demonstrates the propagation of changes inside a product variant. This graph focuses on how Markers are created.
![the propagation of changes troughout the project, if a file gets edited.](https://github.com/tcerny/VariantSync/blob/issue-52/doc/pictures/changePropagation.PNG)

# Patches Propagation
The following graph demonstrates the propagation of changes inside a product variant. This graph focuses on how patches get created and moved to the view.
![describes the propagation of a patch throughout the project](https://github.com/tcerny/VariantSync/blob/issue-52/doc/pictures/patchPropagation.PNG)



Wichtige Fuktionen:
...


