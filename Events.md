| EventType                    | Sender                      | function                           | Receiver                    | triggered function              |
|------------------------------|-----------------------------|------------------------------------|-----------------------------|---------------------------------|
| CONFIGURATIONPROJECT_SET     | ConfigurationProject        | setFeatureProject                  | ConfigurationProjectManager | -                               |
| CONFIGURATIONPROJECT_SET     | ConfigurationProject        | setFeatureProject                  | DynamicContextPopupItems    | update                          |
| CONFIGURATIONPROJECT_SET     | ConfigurationProject        | setFeatureProject                  | SelectContextContribution   | updateCCombo                    |
| CONFIGURATIONPROJECT_SET     | ConfigurationProject        | setFeatureProject                  | PartAdapter                 | updateEditorMarkers             |
| CONTEXT_CHANGED              | FeatureContextManager       | getActual\setActual                | PatchesManager              | closeActualPatch                |
| CONTEXT_CHANGED              | FeatureContextManager       | getActual\setActual                | PatchesManager              | closeActualPatch                |
| CONTEXT_CHANGED              | FeatureContextManager       | getActual\setActual                | sourcefocus                 | updateTreeViewer\updateTargets  |
| CONTEXT_CHANGED              | FeatureContextManager       | getActual\setActual                | targetfocus                 | updateTreeViewer                |
| CONTEXT_CHANGED              | FeatureContextManager       | getActual\setActual                | targetfocus                 | updateTreeViewer                |
| FEATURECONTEXT_ADDED         | FeatureContextManager       | importFeaturesFromModel/addContext | SelectContextContribution   | updateCCombo                    |
| FEATURECONTEXT_ADDED         | FeatureContextManager       | importFeaturesFromModel/addContext | DynamicContextPopupItems    | update                          |
| FEATURECONTEXT_ADDED         | FeatureContextManager       | importFeaturesFromModel/addContext | featurecontext              | updateEditorMarkers             |
| FEATURECONTEXT_ADDED         | FeatureContextManager       | importFeaturesFromModel/addContext | sourcefocus                 | new ComboBoxSelectionDispatcher |
| FEATURECONTEXT_ADDED         | FeatureContextManager       | importFeaturesFromModel/addContext | sourcefocus                 | new ComboBoxSelectionDispatcher |
| FEATURECONTEXT_CHANGED       | FeatureContextManager       | setContext                         | SelectContextContribution   | updateCCombo                    |
| FEATURECONTEXT_CHANGED       | FeatureContextManager       | setContext                         | PartAdapter                 | updateEditorMarkers             |
| FEATURECONTEXT_CHANGED       | FeatureContextManager       | setContext                         | PartAdapter                 | updateEditorMarkers             |
| CONFIGURATIONPROJECT_CHANGED | ConfigurationProjectManager | initalize/getConfigurationProject  | SelectContextContribution   | updateCCombo                    |
| CONFIGURATIONPROJECT_CHANGED | ConfigurationProjectManager | initalize/getConfigurationProject  | resourcechanges             | updateTreeViewer                |
| CONFIGURATIONPROJECT_CHANGED | ConfigurationProjectManager | initalize/getConfigurationProject  | PartAdapter                 | updateEditorMarkers             |
| CONFIGURATIONPROJECT_CHANGED | ConfigurationProjectManager | initalize/getConfigurationProject  | resourcechanges             | updateTreeViewer                |
| CONFIGURATIONPROJECT_CHANGED | ConfigurationProjectManager | initalize/getConfigurationProject  | sourcefocus                 | updateTreeViewer/updateTargets  |
| INITALIZED                   | ConfigurationProjectManager | initalize                          | resourcechanges             | updateTreeViewer                |
| INITALIZED                   | ConfigurationProjectManager | initalize                          | targetfocus                 | updateTreeViewer                |
| INITALIZED                   | ConfigurationProjectManager | initalize                          | sourcefocus                 | updateTreeViewer/updateTargets  |
| CONTEXT_RECORDING_STOP       | MappingManager              | setActive                          | PatchesManager              | closeActualPatch                |
| CONTEXT_RECORDING_START      | MappingManager              | setActive                          | -                           | -                               |
| PATCH_CLOSED                  | PatchesManager               | closeActualPatch                    | resourcechanges             | updateTreeViewer                |
| PATCH_CLOSED                  | PatchesManager               | closeActualPatch                    | targetfocus                 | updateTreeViewer                |
| PATCH_CLOSED                  | PatchesManager               | closeActualPatch                    | sourcefocus          |updateTreeViewer/updateTargets  |
| PATCH_ADDED                   | ResourceChangeVisitor        | handleAdded/Removed/ChangedResource | resourcechanges             | updateTreeViewer                |
| PATCH_ADDED                   | ResourceChangeVisitor        | handleAdded/Removed/ChangedResource | targetfocus                 | updateTreeViewer                |
| PATCH_ADDED                   | ResourceChangeVisitor        | handleAdded/Removed/ChangedResource | sourcefocus                 | updateTreeViewer/updateTargets  |
| PATCH_ADDED                   | ResourceChangeVisitor        | handleAdded/Removed/ChangedResource | PartAdapter                  | updateEditorMarkers |
| PATCH_CHANGED                   | ResourceChangeVisitor        | handleAdded/Removed/ChangedResource | resourcechanges             | updateTreeViewer                |
| PATCH_CHANGED                   | ResourceChangeVisitor        | handleAdded/Removed/ChangedResource | targetfocus                 | updateTreeViewer                |
| PATCH_CHANGED                   | ResourceChangeVisitor        | handleAdded/Removed/ChangedResource | sourcefocus                 | updateTreeViewer/updateTargets  |
| PATCH_CHANGED                   | ResourceChangeVisitor        | handleAdded/Removed/ChangedResource | PartAdapter                  | updateEditorMarkers |
| PATCH_CHANGED                   | targetfocus                          | widgetSelected | resourcechanges             | updateTreeViewer                |
| PATCH_CHANGED                   | targetfocus                          | widgetSelected | targetfocus                 | updateTreeViewer                |
| PATCH_CHANGED                   | targetfocus                          | widgetSelected | sourcefocus                 | updateTreeViewer/updateTargets  |
| PATCH_CHANGED                   | targetfocus                          | widgetSelected | PartAdapter                  | updateEditorMarkers |

| PATCH_CHANGED                   | sourcefocus        | widgetSelected | resourcechanges             | updateTreeViewer                |
| PATCH_CHANGED                   | sourcefocus        | widgetSelected | targetfocus                 | updateTreeViewer                |
| PATCH_CHANGED                   | sourcefocus        | widgetSelected | sourcefocus                 | updateTreeViewer/updateTargets  |
| PATCH_CHANGED                   | sourcefocus        | widgetSelected | PartAdapter                  | updateEditorMarkers            |

The following is a list of `VariantSyncEvents`:

The context was changed.
CONTEXT_CHANGED,

A feature expression was added
FEATURECONTEXT_ADDED,

A feature expression was changed
FEATURECONTEXT_CHANGED,

 A feature expression was removed
FEATURECONTEXT_REMOVED,

Recording was started
CONTEXT_RECORDING_START,

Recording was stopped
CONTEXT_RECORDING_STOP,

The actual patch was changed
PATCH_CHANGED,

A new patch has been opened
PATCH_ADDED,

A patch has been closed
PATCH_CLOSED,

A configuration project is setted
CONFIGURATIONPROJECT_SET,

The configuration project has changed
CONFIGURATIONPROJECT_CHANGED,

A variant was added
VARIANT_ADDED,

A variant was removed
VARIANT_REMOVED,

Call after all projects are initalized
INITALIZED