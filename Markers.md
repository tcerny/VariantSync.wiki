`IVariantSyncMarker` -> `AMarkerInformation`

`IMarkerHanlder` -> `AMarkerHandler` -> `DefaultMarkerHandler`

`CodeMappingManager`{ `SourceFiles` { `CodeMapping` { `IVariantSyncMarker` } } }

`CodeMappingFormat`

`MarkerUtils`

`org.eclipse.IMarker`

Markers show where changes occured. Markers are matched to a line inside of a file.
`IVariantSYncMarker` gets aggregated in `CodeMapping`, which gets aggregated in `SourceFile`, gets aggregated in `MappingManger`. Demonstrated in [Main DataStructure](https://github.com/tcerny/VariantSync/wiki/Main).
`CodeMappingFormat` is used to store the contents of `CodeMappingManager` inside of a XML file.
`DefaultMarkerHandler` is a utility class that helps to transform Deltas into Markers.
`MarkerUtils` is a utility class, that helps adding `eclipse.Marker` to the workspace.
