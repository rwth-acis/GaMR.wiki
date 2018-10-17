
# Platform Organization

The GaMR framework is supported by different platforms.
The base version is developed and tested for the Microsoft HoloLens.
New features and changes will be implemented for this version first and after this, they are made available for the other platforms.

## Git Organization

The different platforms are organized in separate branches:

![Platform Branches](images/Organization/BranchOrganization.png)

| Branch    | Function                         | Platform  |
| ---       | ---                              | ---       |
| master    | stable versions                  | Windows (HoloLens)  |
| develop   | main development of new features | Windows (HoloLens)  |
| htc\_vive | development of a VR version      | HTC Vive  |
| desktop\_support | development of a desktop version which can be operated using a mouse | Windows |
| ar\_core  | mobile version using ARCore      | Android/iOS |

**Important**
Platform specific branches like htc\_vive or desktop\_support contain adaptions of the main program.
Merging operations should only be performed from the develop branch onto the platform specific branch but not into the other direction.