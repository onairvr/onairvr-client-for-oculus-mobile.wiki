### <a name="airvrcamera">AirVRCamera</a>
Only MonoBehaviour component you have to add to your scene. Attached to the Unity's main VR camera, it instantiates all fundamental components including input device handlers and onAirVR audio source.

##### Fields On Inspector
<a name="airvrcamera-enable-audio"></a>
```
Enable Audio : bool
```
* If true, instantiates a 2D stereo audio source which plays audio data from onAirVR Server.

<a name="airvrcamera-audio-mixer-group"></a>
```
Audio Mixer Group : UnityEngine.Audio.AudioMixerGroup
```
* Routes audio data of the onAirVR audio source which is created when [Enable Audio](/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera-enable-audio) is true, to a Unity's audio mixer group.

----

### <a name="airvrclient">AirVRClient</a>
Fundamental component responsible for onAirVR client startup/shutdown and session connection/playback.

##### Static Variables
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

![Figure 6.](/onairvr/onairvr-client-for-oculus-mobile/wiki/images/fig6.png)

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
