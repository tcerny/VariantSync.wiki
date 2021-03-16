IVariantSyncMarker -> AMarkerInformation

IMarkerHanlder -> AMarkerHandler -> DefaultMarkerHandler


Markers show where changes accured. Markers are matched to a line inside of a file.
IVariantSYncMarker gets aggregated in CodeMappings, which get aggregated in SourceFiles, get aggregated in MappingManger. Demonstrated in [Main DataStructure](https://github.com/tcerny/VariantSync/wiki/Main)
DefaultMarkerHandler is a Utility class for Markers.