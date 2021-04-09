`VariantSyncPlugin`{ `ConfigurationProjectManager` }

Besides being the activator class for the plugin, 
`VariantSyncPlugin` is a central class with a lot of static methods that gets called throughout the Project, to receive and update Information.
Thus `VariantSyncPlugin` provides multiple functions.

One important function of the `VariatnSyncPlugin` is, that it gives access to the main datastructure elements
of the current `ConfigurationProject`. These are the `MappingManager`, `FeatureContextManager`, `PatchesManager`. It does so via the `ConfigurationProjectManager`.



An other important Function of the `VariatnSyncPlugin` is the propagation of Events throughout the project.
`VariatnSyncPlugin` has a list of `IEventListeners`. To throw an Event, classes can call the static method fireEvent which gets called to propagate `IVariantSyncEvents` and `FeatureIdeEvents`.
`VariatnSyncPlugin` then passes the Events to `IEventsListeners` after it receives one.


`VariatnSyncPlugin`  provides an interface to access the eclipse `ITextEditor`, `IWorkbenchWindow` and `Shell`.
And handles other UI related task like connecting the `PartAdapter` to the Workbench.

Another importatn class closely connected to the `VariantSyncPlugin` is `ConfigurationProjectManager`.



The `ConfigurationProjectManager` has a HashMap of `IFeatureProject` and `ConfiguaritionPoject`.
Finds Variants `IProjects` for a `IFeatureProject`.

Does initial task of searching through workspace, to find the FeatureIDEproject and the product variants.

Knows the active, currenly selected, `IFeatureProject`\`ConfiguaritionPoject`.



