# Migration to other Systems

This page contains some important aspects for the migration of the framework to other systems:

## General

The main functionality which requires platform-dependent changes is the authorization procedure:

The authorization uses the service by the [Learning Layers](https://api.learning-layers.eu/o/oauth2/). The application is registered at this service as a client. If the user authorization succeeds, the login website redirects to the custom URL-scheme `gamr://`.
This URL-scheme has been defined as the redirect URI at the learning layers.
The app needs to react to this URL-scheme so that it automatically reopens after authorization. This step is also important as it receives the access token from the parameters of the redirect URL. Since this reaction behavior is platform-dependent, it needs to be defined individually for each platform.

> Make sure that the platform-specific application can react on the
> URL-scheme `gamr://`.
> For instance on the Universal Windows Platform this has to be defined as a protocol in the manifest file.

Moreover, the final application also needs to contain platform specific code which can query whether the application was launched due to the URL-scheme. It also needs to be able to query for the URL in order to store the *access token* which is included in the redirect URL of the Learning Layers authorization. The extracted access token can be stored in the `AuthorizationManager`. It the using statement `using UnityEngine` is added to the generated file, the game object which contains the `AuthorizatonManager` can be accessed the same way as in any other script by `GameObject.Find()`.

> Search for an event or a callback function in the generated app which is triggered if the application is (re-)opened due to the URL-scheme. Make sure that it is possible to query for the exact URL-address to get its parameters, i.e. the access token. Extract the access token and transfer it to the `AuthorizationManager`.


## Universal Windows Platform

On the universal windows platform, the URL-scheme is defined as a protocol in the app-manifest. The code which stores the access token from the redirect URL can be found in the generated [`App.cs`](https://github.com/rwth-acis/GaMR/blob/master/Frontend/GaMR/App/GaMR/App.cs) in the function `ApplicationView_Activated`.

> The changes to the platform-specific application only need to be performed once after Unity generates the app for the first time. After this Unity will only update the created solution but the code is not regenerated. Thus, the changes for the custom redirect URL are preserved if the app is re-generated.


## HTC Vive

This section contains a documentation of all platform specific changes to migrate GaMR to the HTC Vive.

### Login

The HTC Vive is baded on a Windows standalone application.
This creates some challenges for the login procedure:
The original login procedure relies on the redirection to the custom URI scheme.
UWP apps can be registered to handle the custom URI scheme but for standalone applications this is more difficult.

As a solution, the custom URI scheme was exchanged with a HTTP listener.
While the login procedure is initated and the user is navigated to the login page, the GaMR application opens a server which listens on the loopback address amd a random free port.
If the login was successful, the redirection now leads to this loopback address with the port.
Using this procedure, the GaMR application can aquire the access token by listening for the requests to the temporary server.
Once the redirection was processed as a request, the server can be closed again.

One drawback of this method is that the user has to be advised what to do next, instead of being presented with the next screen automatically.
However, this is not really an issue since the login using a browser already requires the user to take off the HTC Vive and login in at the desktop computer.
This is also more convenient than typing the credentials on a VR keyboard.

The Open ID Connect flow also had to be changed from the implicit flow to the authorization code flow.
In the implict flow, the redirection from the successful login to the app already contains the access token.
However, the access token is tranferred as a URI fragment.
URI fragments are immediately consumed by the browser.
Using the described new solution with a temporary server, the access token cannot be read because the URI fragment stays in the browser and cannot be read by the server.

In the authorization code flow, an additional step is introduced:
The redirection contains an authorization code instead of the access token.
In order to aquire the access token, the application has to post an additional request to the server, stating the authorization code, the client id and the client secret.
The answer of the login server contains the access token as an URI parameter.

### Input

GaMR for HoloLens uses the HoloToolkit's input manager.
For the different interaction methods on the HTC Vive, a custom input manager was implemented.
It uses the same interfaces as the original input manager.
This means that the same methods can be called on interactable elements like buttons.
Therefore, all interaction elements can be kept as-is.

The tap gestures on the HoloLens were replaced with a laser pointer-system on the motion controller.
The menu button on the controller can toggle a laser pointer which can be used for interaction.

### Teleportation

Uses can move around in VR by walking in the tracked area.
However, this does not solve the challenge of traveling longer distances or visiting places which are outside of the tracking area's reach.
The problem was tackled by implementing a teleportation functionality.
Users can press the touch pad on the controller and are presented with an arc.
It starts at the controller and bends down according to gravity.
The point where it hits the floor, is highlighted.
Once the user releases the touch pad button again, he or she is teleported to this position.
Developers can define allowed and disallowed layers.
If the user points to a disallowed layer, the ray turns red and a red X will indicate that it is not possible to teleport to the chosen location.

The basis of the arc teleport is the formula which calculates the trajectory of trown objects.
The input to the formula is the time since throwing the object.
The formula is sampled at discrete time steps which yields a series of 3D points in space.

There are two different subprocedures which are happening while the arc is active:
1. The arc is visualized and rendered.
2. A bent raycast is performed along the arc to find the point where it hits a collider.

Both procedures use the described strategy of sampling the throwing curve.
For the visualization, the points are connected by small cuboids.
They are positioned in the middle between two neighboring points and rotated so that their forward axis matches the vector spanned between the two vectors.
After this, they are scaled along their local forward axis to match the distance between the two points.
This is done for all points.
Additionally, an animation was implemented where the segments of the arc slide along the throwing curve.
This was realized by introducing an increasing time offset when sampling the curve.

The bent raycast was also realized by sampling the throwing curve.
Straight raycasts are performed between the two neighboring points.
The procedure starts at the point which is closest to the controller and works its way down the arc.
This way, it is ensured that a found collision is actually the first collision.

Raycasting is an expensive operation with regard to performance.
Thus, the step size for sampling the curve can be set independently.
It is set to be larger for raycasting.