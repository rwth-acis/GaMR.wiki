# Information Manager

The `InformationManager` stores the central values which need to be accessed by a range of different components.

## Accessible Values

Some values like the port numbers `portBackend` and `portGamification` are constant in the code since they are determined by the framework's [system architecture](https://github.com/rwth-acis/GaMR/wiki/SystemArchitecture).

The following values can be changed by other scripts and are also exposed to the user in the settings menu.

- **BackendServer**: The IP address of the model backend server; This value should be entered without the "http" in the beginning.
- **FullBackendAddress** *(read-only)*: Returns the full address of the model backend. It adds the "http" prefix and combines the `BackendServer` and `portBackend` values.
- **GamificationServer**: The IP address of the gamification framework's backend. This value should be entered without the "http" in the beginning.
- **FullGamificationAddress** *(read-only)*: Returns the full address of the gamification framework's backend. It adds the "http" prefix and combines the `GamificationServer` and `portGamification` values.
- **SharingServer**: The full IP-address of the sharing server. If this value is changed, the framework automatically tries to establish a connection to the sharing server.
- **SharingEnabled**: If this is set to `true`, the functionality of the shared experience is activated and the framework will connect to the sharing server. Otherwise, the sharing components are deactivated and the framework will not register itself in a shared session.
- **CollisionEnabled**: If this is set to `true`, the `SpatialMappingManger` is activated. This manager creates a mesh from the continuous 3D scan of the environment. Thus, all windows and 3D models will react to the environments obstacles. If the framework is operated in small rooms it is recommended to disable this setting.
- **PlayerType**: This value can be set to *ALL*, *AUTHOR*, *STUDENT*. Based on this setting, the framework displays different modes to the user.

## Player Types

There are three payer types:

- All
	- This setting should only be used for debugging purposes.
- Author
	- Authors may create and edit quizzes. If an author selects a quiz, it can be edited similarly to the annotations. Additionally, authors may change the image of a badge.
- Student
	- Students can take quizzes but not alter them. If they select a quiz, the are asked to specify the direction of the questions. After this, they can match the annotation texts and locations. Students cannot change badge images but they can win the badge once they succeeded in the quiz.

Both students and authors are allowed to add or edit annotations.

## Saving and Loading

The specified values are automatically saved if the app is not in focus anymore, e.g. if the user closes the app or returns to the home screen.  Similarly, the values are loaded if the app gains the focus again. This may happen if the app is started initially or if it is already running and is resumed.

The serialization and de-serialization of the values is performed using Unity's `PlayerPrefs`. 