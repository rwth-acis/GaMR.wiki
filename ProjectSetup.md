
# Project Setup

# Frontend

The frontend-Unity-project needs two more libraries which are not included in the Github repository. They have to be included prior to development.

1. Download the [MixedRealityToolkit-Unity](https://github.com/Microsoft/MixedRealityToolkit-Unity).
- Open the downloaded folder and navigate to the `Assets` folder.
- Copy the folder `MixedRealityToolkit` inside of this `Assets` folder into GaMR's `Assets` folder.

3. It is necessary to install [Blender](https://www.blender.org/) in order to import the *.blend* 3D-files into Unity.
This tool can also be used to convert 3D models from formats like *.obj* or *.stl* to *.x3d*.


2. Furthermore, the [Unity Test Tools](https://www.assetstore.unity3d.com/en/#!/content/13802) are required.
- They can be downloaded inside of Unity as they are available in the Unity Asset Store:
- Inside Unity go to `Window > Asset Store` or press `Ctrl + 9`. This should open the asset store.
- Search for "Unity Test Tools" and select the project.
- Click Import and select all components.

> ***Please note that the Unity Test Tools are not available anymore. A solution to this will be uploaded shortly.***


## Compilation

In Unity go to `File > Build Settings`. Make sure that "`Scenes/Login`" and "`Scenes/Scene` are added to the build. The platform needs to be set to `Windows Store`.  The following settings should be present:

Setting | Value
--- | ---
SDK | Universal 10
Target device | HoloLens
UWP Build Type | D3D
UWP SDK | Latest installed
Build and Run on | Local machine
Copy references | [ ]
Unity C# Projects | [X]
Development Build | [ ]


Hit `Build` in order to build the project. Select the folder `App` as the target. Once the process has finished, open the "App"-folder and open the generated Visual Studio solution `GaMR.sln`. In Visual Studio, find the run button at the top with the green "play" icon. Use the dropdown-menu on this button and set it to `Remote Machine` (or `HoloLens Emulator` if you are using the emulator). If done for the first time, a dialog opens up where the address of the HoloLens can be entered. Also make sure that the Visual Studio solution is set to `Release` and `x86` in the dropdown menus on the left of the run-button. After that, the run button can be pressed in order to start building the app and deploying to the HoloLens.

### Aspects regarding UWP / HoloLens builds
*The following is only necessary if you did not choose the already existing `App` folder of this repository as the build target folder:*

After the project has been build in Unity, make sure that the file `App.cs` under `<CustomTargetFolder>/GaMR` is replaced with the provided `App.cs` from this repository. Also replace the `Package.appxmanifest` with the provided version. (both files can be found [here](https://github.com/rwth-acis/GaMR/tree/master/Frontend/GaMR/App/GaMR)). The provided version of these files contains the code which necessary to react on the custom url scheme `gamr://`. 


# Backend

The backend requires dependencies which are administered by Maven. Those dependencies are:
- Jetty to provide the server
- Jersey to provide the RESTful services
- Jackson FasterXML for JSON serialization