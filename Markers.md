IVariantSyncMarker -> AMarkerInformation

IMarkerHanlder -> AMarkerHandler -> DefaultMarkerHandler

CodeMappingManager{ SourceFiles { CodeMapping { IVariantSyncMarker } } }

CodeMappingFormat

Markers show where changes accured. Markers are matched to a line inside of a file.
IVariantSYncMarker gets aggregated in CodeMappings, which gets aggregated in SourceFiles, gets aggregated in MappingManger. Demonstrated in [Main DataStructure](https://github.com/tcerny/VariantSync/wiki/Main).
CodeMappingFormat is used to store the contents of CodeMappingManager inside of a XMl file.
DefaultMarkerHandler is a Utility class for Markers.