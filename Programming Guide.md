## <a name="how-onairvr-client-works">How onAirVR Client Works</a>
When you connect and play onAirVR using [AirVRClient.Connect()](/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrclient-connect) / [AirVRClient.Play()](/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrclient-play), 
1. onAirVR Client starts to send input data including head pose at the app frame rate.
2. onAirVR Server updates its eye cameras using the received head pose, renders its scene to a video frame, and encodes/sends the frame back to onAirVR Client.
3. onAirVR Client decodes the received frame, then 
4. Renders the frame at early time of game rendering process so that objects in the scene of client app are rendered over the frame. 

![Figure 4.](/onairvr/onairvr-client-for-oculus-mobile/wiki/images/fig4.png)

<br>

## <a name="input">Input</a>
onAirVR Client automatically detects connected input devices of Oculus Mobile and sends their state to onAirVR Server. It also creates its own visual presentation for a tracked controller. That means you don't need to take care of input devices except for your own UI implementation of your client app. 

Belows are input devices onAirVR Client for Oculus Mobile currently supports :
* Oculus Touch
* GearVR Touchpad
* XBox compatible controller
* GearVR Controller

<br>

## <a name="audio">Audio</a>
[AirVRCamera](/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera) creates a 2D stereo audio source which plays audio data from onAirVR Server if [AirVRCamera.Enable Audio](/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera-enable-audio) is true. It is worth noting that you may set an audio mixer group to [AirVRCamera.Audio Mixer Group](/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera-audio-mixer-group) if you want to use Unity audio mixer system.

![Figure 5.](/onairvr/onairvr-client-for-oculus-mobile/wiki/images/fig5.png)


