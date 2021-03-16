VariantSync documentation:

The documentation differentiates between the main datastructure, the view, events and interfaces (so far). The rest is blue.

![legend of documentation pictures](https://github.com/tcerny/VariantSync/blob/issue-52/doc/pictures/legende.PNG)

Abstract/ implementation


session start/stop for feature.
deltas are changes to the files.
patches are a group of patches.
AMarkerinformation



The main_datastructure stores (per file) mapppings of markers inside the SourceFile. The MappingManager stores these SourceFiles per ConfigurationProject. The PatchesManager stores Patches per session, for a ConfigurationProject. The FeatureContextManager stores information related to the FeaureContext, like for example the currently selected FeatureContext, also per ConfigurationProject. ConfigurationProjectManager stores all ConfigurationProjects. VariantSyncPlugin is the activator class for the Eclipe Plugin (extends AbstractUIPlugin). It stores the ConfigurationProjectManager and propagates Events throughout the Plugin.
![the main datastructure stores state about features, changes and markers per project.](https://github.com/tcerny/VariantSync/blob/issue-52/doc/pictures/mainStructure.PNG) 






Change propagation:
![the propagation of changes troughout the project, if a file gets edited.](https://github.com/tcerny/VariantSync/blob/issue-52/doc/pictures/changePropagation.PNG)

Patch propagation:
![describes the propagation of a patch throughout the project](https://github.com/tcerny/VariantSync/blob/issue-52/doc/pictures/patchPropagation.PNG)