IPatch -> APatch

IPatchFactory -> DefaultPatchFactory

PatchesManager


Patches are a collection of Deltas, that were created inside of an editing Session of a feature.
Patches get sychronized to other Variants. Patches are used in the views TargetFocus, SourceFocus and ResourceChanges.
DefaultPatchFactory is helper class for creating Patches.
PatchesManager is a storage class for Patches.
How Patchs get used inside of the Project is demonstrated in [patchPropagation](https://github.com/tcerny/VariantSync/wiki/Main).