`VariantSyncPlugin`{ `ConfigurationProjectManager` }

Is a central static Class that gets called throughout the Project, to receive and update Information.
It has multiple Mechanisms to do so.

One important function of the `VariatnSyncPlugin` is, that it gives access to the maindatastructure elements
of the current `ConfigurationProject`. These are the `MappingManager`, `FeatureContextManager`, `PatchesManager` via the `ConfigurationProjectManager`.



An other important Function of the `VariatnSyncPlugin` is the propagation of Events throughout the project.
`VariatnSyncPlugin` has a list of `IEventListeners`. To throw an Event classes can call the static method fireEvent which gets called to propagate `IVariantSyncEvents` and `FeatureIdeEvents`.
`VariatnSyncPlugin` then passes the Events to `IEventsListeners` after it receives one.


`VariatnSyncPlugin`  provides an interface to access the eclipse `ITextEditor`, `IWorkbenchWindow` and `Shell`.
And handles other UI related task like connecting the `PartAdapter` to the Workbench.

The `ConfigurationProjectManager` has a HashMap of `IFeatureProject` and `ConfiguaritionPoject`.
Finds Variants `IProjects` for a `IFeatureProject`.

`ConfiguaritionPoject` represents a `IFeatureProject`, but adds additional Information.
`ConfiguaritionPoject` has a List of `IProjects` and a single `IFeatureProject`.

Knows the active, currenly selected, `IFeatureProject`\`ConfiguaritionPoject`.

ConfigurationProject:

-contains an IFeatureProject, which represents the currently selected Variant/Config e.g. "NotePadA.config"

-contains a List of IProject, which are all Project Variants in the workspace.

The ConfigurationProjectManager







