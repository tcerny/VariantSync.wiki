keeps track of active and non active `MappingManager`, `FeatureContextManager`, `PatchesManager`.

has static method fireEvent which gets called to propagate `IVariantSyncEvents` and `FeatureIdeEvents`.

has a list of `IEventListeners`
passes Events to `IEventsListeners` after it receives one.

.getActiveWorkbenchWindow().getActivePage().getActiveEditor()
