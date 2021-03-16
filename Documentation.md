VariantSync documentation:

The documentation differentiates between the main datastructure, the view, events and interfaces (so far). The rest is blue.

![legend of documentation pictures](https://github.com/tcerny/VariantSync/blob/issue-52/doc/pictures/legende.PNG)


Inside of VariantSync:

ConfigurationProject represents a project for a Variant e.g. "NotePadA.config" and the corresponding project in the workspace.

Deltas store the changes of files.

A Patch is a group of changes.

Markers show where changes accured.
Markers are matched to a line inside of a file.


Inside of Eclipse:

I

A File in the workspace is represented by the eclipse class IFile.

A Project in the workspace is reprsented by the eclipse class IProject.

A FeatureProject from FeatureIDE is 
IFeatureProject.

session start/stop for feature.



Main datastructure:
The main_datastructure stores information as follows.
Mapppings of markers are stored inside the SourceFile, which collects all the mapping for a single file. The MappingManager stores these SourceFiles per ConfigurationProject, which represents a ..... The PatchesManager stores Patches per session, for a ConfigurationProject. The FeatureContextManager stores information related to the FeaureContext, like for example the currently selected FeatureContext, also for a single ConfigurationProject. ConfigurationProjectManager stores all ConfigurationProjects. VariantSyncPlugin is the activator class for the Eclipe Plugin (extends AbstractUIPlugin). It stores the ConfigurationProjectManager and propagates Events throughout the Plugin.

FeatureContextManager stores FeaturContext. PatchesManager stores Patches. 
![the main datastructure stores state about features, changes and markers per project.](https://github.com/tcerny/VariantSync/blob/issue-52/doc/pictures/mainStructure.PNG) 






The following graph demonstrates the propagation of changes inside a product variant. This graph focuses on how Markers are created.
![the propagation of changes troughout the project, if a file gets edited.](https://github.com/tcerny/VariantSync/blob/issue-52/doc/pictures/changePropagation.PNG)

The following graph demonstrates the propagation of changes inside a product variant. This graph focuses on how patches get created and moved to the view.
![describes the propagation of a patch throughout the project](https://github.com/tcerny/VariantSync/blob/issue-52/doc/pictures/patchPropagation.PNG)