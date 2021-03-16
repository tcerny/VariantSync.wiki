IVariantSyncMarker -> AMarkerInformation

IMarkerHanlder -> AMarkerHandler -> DefaultMarkerHandler


Markers show where changes accured. Markers are matched to a line inside of a file.
IVariantSYncMarker gets aggregated in CodeMappings, which gets aggregated in SourceFiles, gets aggregated in MappingManger. Demonstrated in [Main DataStructure](https://github.com/tcerny/VariantSync/wiki/Main).
DefaultMarkerHandler is a Utility class for Markers.