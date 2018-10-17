# Scene Organization

There are two scenes in the project.
One scene is displayed prior to login and one scene is displayed after login.
This organization guarantees that the content which is shown after login cannot be viewed before the login has succeeded.

## Login

The login scene is the startup scene which is displayed if a user starts the app.
It can be found in the *Scenes* folder of the assets and is named *Login*.
It mainly consists of the login menu which will redirect the user to a login webpage and to the main scene if the login was successful.

![Login Scene Organization](images/Organization/LoginSceneOrganization.png)

| Number | Object Description |
| --- | --- |
| **1** | Main Camera. This camera has been imported as a prefab from the MixedRealityToolkit (HoloLens and Desktop version only). Users will look through this camera and attached scripts of the MixedRealityToolkit handle the synchronization of head movements and camera movements. |
| **2** | InteractiveMeshCursor *(HoloLens only)*. This object has been imported as a prefab from the MixedRealityToolkit. It is the gaze cursor which is displayed in the middle of the screen. |
| **3** | UITextPrefab *(HoloLens only)*. This text is attached to the screen and shows up if the user is too close to an object. It will be removed in a future version. |
| **4** | Start Menu. The start menu contains the 3D user interface. |
| **5** | Directional Light. This light acts as a sun and provides the necessary brightness to light the scene. |
| **6** | Consistent Managers. Contains manager scripts which should be available in all following scenes. Managers on this object can be used to transfer data to another scene. If the program goes back to this scene, the managers will persist, i.e. changed runtime values will be used. |
| **7** | Local Managers. Contains manager scripts which should only occur in the local scene. If the scene is changed, the managers are destroyed. If at a later point, the program goes back to this scene, these managers will use their startup values again, i.e. no value changes from the first visit to the scene are saved. |

> Note that the main configuration of global managers is done in the login scene since this scene will always initialize the global managers.
> For debugging reasons, the global managers have also been set up in the main scene.
> If debugging starts in the main scene, they will be used.
> If debuggin starts in the login scene and transitions to the main scene, the global managers of the login scene are used.
> Values of the global managers in the main scene may not be up to date since they are only required for testing.

## Main Scene

The main scene, simply named *Scene* in the Unity project contains the main functionality.