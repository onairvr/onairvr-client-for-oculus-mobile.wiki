### <a name="airvrcamera">AirVRCamera</a>
Only MonoBehaviour component you have to add to your scene. Attached to the Unity's main VR camera, it instantiates all fundamental components including input device handlers and onAirVR audio source.

##### Fields On Inspector
<a name="airvrcamera-video-bitrate"></a>
```
Video Bitrate : enum
```
* Selects one of the presets on video bitrate
    * Low : up to 16 Mbps
    * Normal : up to 28 Mbps
    * High : up to 40 Mbps
    * Best : up to 48 Mbps

<a name="airvrcamera-enable-audio"></a>
```
Enable Audio : bool
```
* If true, instantiates a 2D stereo audio source which plays audio data from onAirVR Server.

<a name="airvrcamera-audio-mixer-group"></a>
```
Audio Mixer Group : UnityEngine.Audio.AudioMixerGroup
```
* Routes audio data of the onAirVR audio source which is created when [Enable Audio](#airvrcamera-enable-audio) is true, to a Unity's audio mixer group.

<a name="airvrcamera-controller-overlay"></a>
```
Controller Overlay : enum
```
* Selects the controller overlay mode
    * Default : shows the default visual representation of controllers
    * Custom : provides your own controller visuals
        * Left/Right controller model
        * Enable pointer : shows a laser from controllers and a cookie texture on the tip of the laser
        * Color Laser : the color of the laser
        * Pointer Cookie : the cookie texture on the tip of the laser
        * Pointer Cookie Depth Scale Multiplier : *\<the scale of cookie quad\>* = *\<the distance between the controller and cookie\>* * *\<depth scale multiplier\>*

<a name="airvrcamera-prefer-real-world-space"></a>
```
Prefer Real World Space : bool
```
* Provides the AirVRRealWorldSpace object via [AirVRCamera.realWorldSpace](#airvrcamera-realworldspace)

#### Properties
<a name="airvrcamera-realworldspace"></a>
```c#
AirVRRealWorldSpace realWorldSpace
```
* the instance of [AirVRRealWorldSpace](#airvrrealworldspace) (returns *null* if [AirVRCamera.Prefer Real World Space](#airvrcamera-prefer-real-world-space) is false.)

----

### <a name="airvrclient">AirVRClient</a>
Fundamental component responsible for onAirVR client startup/shutdown and session connection/playback.

##### Static Properties
<a name="airvrclient-delegate"></a>
```c#
AirVRClient.EventHandler Delegate
```
* Instance of interface through which events are notified

<a name="airvrclient-connected"></a>
```c#
bool connected
```
* True if the onAirVR client session is being connected.

<a name="airvrclient-playing"></a>
```c#
bool playing
```
* True if the onAirVR client session is receiving video/audio streaming from onAirVR Server.

##### Static Functions
<a name="airvrclient-connect"></a>
```c#
void Connect(string address, int port, string userID = "")
```
* Requests to connect to an onAirVR Server content program.
* Parameters
  * *address* : IP Address of the PC where the onAirVR Server program is running
  * *port* : Port number of the onAirVR Server program
  * *userID* : identification data onAirVR Server can refer. See [Best Practices](https://github.com/onairvr/onairvr-server-for-unity/wiki/Best-Practices) of onAirVR Server documentation to know how to use in detail. 

<a name="airvrclient-play"></a>
```c#
void Play()
```
* Requests to start video/audio streaming from the connected onAirVR Server.

<a name="airvrclient-stop"></a>
```c#
void Stop()
```
* Requests to stop video/audio streaming from the connected onAirVR Server.

<a name="airvrclient-disconnect"></a>
```c#
void Disconnect()
```
* Requests to disconnect the current onAirVR client session.

----

### <a name="airvrclient-eventhandler">AirVRClient.EventHandler</a>
Interface through which [AirVRClient](#airvrclient) events are notified. You might implement this interface and set to [AirVRClient.Delegate](#airvrclient-delegate) to do something for events on client errors or connection/playback states. The below figure describes which events are occurred when in [AirVRClient](#airvrclient). 

![Figure 6.](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/images/fig6.png)

##### Public Functions
<a name="airvrclient-eventhandler-airvrclientfailed"></a>
```c#
void AirVRClientFailed(string reason)
```
* Called when onAirVR Client fails to startup
* Parameters
  * *reason* : reason why startup is failed

<a name="airvrclient-eventhandler-airvrclientconnected"></a>
```c#
void AirVRClientConnected()
```
* Called when onAirVR client session is connected. Occurs after [AirVRClient.Connect()](#airvrclient-connect).

<a name="airvrclient-eventhandler-airvrclientplaybackstarted"></a>
```c#
void AirVRClientPlaybackStarted()
```
* Called when starting video/audio streaming from onAirVR Server is successfully requested. Occurs after [AirVRClient.Play()](#airvrclient-play) or the user puts on the HMD (i.e. *OVRManager.isUserPresent* is true).

<a name="airvrclient-eventhandler-airvrclientplaybackstopped"></a>
```c#
void AirVRClientPlaybackStopped()
```
* Called when stopping video/audio streaming from onAirVR Server is successfully requested. Occurs after [AirVRClient.Stop()](#airvrclient-stop) or the user takes off the HMD (i.e. *OVRManager.isUserPresent* is false).

<a name="airvrclient-eventhandler-airvrclientdisconnected"></a>
```c#
void AirVRClientDisconnected()
```
* Called when onAirVR client session is disconnected.

---
### <a name="airvrrealworldspace">AirVRRealWorldSpace</a>
Helps to set the tracking origin to a point in the real world. Please read [Programming Guide - Real World Space](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/Programming-Guide#real-world-space) to see how it works.

```c#
void SetRealWorldOrigin(Vector3 positionInGameWorldSpace)
```
* Set a point in the game world space as the origin in the real world

```c#
void SetRealWorldFront(Vector3 positionInGameWorldSpace)
```
* Set a point in the game world space as a point in front of the origin in the real world
