## <a name="how-onairvr-client-works">How onAirVR Client Works</a>
When you connect and play onAirVR using [AirVRClient.Connect()](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrclient-connect) / [AirVRClient.Play()](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrclient-play), 
1. onAirVR Client starts to send input data including head pose at the app frame rate.
2. onAirVR Server updates its eye cameras using the received head pose, renders its scene to a video frame, and encodes/sends the frame back to onAirVR Client.
3. onAirVR Client decodes the received frame, then 
4. Renders the frame at early time of game rendering process so that objects in the scene of client app are rendered over the frame. 

![Figure 4.](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/images/fig4.png)

<br>

## <a name="controller-overlay">Controller Overlay</a>
onAirVR server allows the client to overlay the visual representation of the hand controllers. There is a default implementation, but you can provide your own visuals. (See [AirVRCamera.Controller Overlay](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera-controller-overlay))

<br>

## <a name="audio">Audio</a>
[AirVRCamera](/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera) creates a 2D stereo audio source which plays audio data from onAirVR Server if [AirVRCamera.Enable Audio](/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera-enable-audio) is true. It is worth noting that you may set an audio mixer group to [AirVRCamera.Audio Mixer Group](/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera-audio-mixer-group) if you want to use Unity audio mixer system.

![Figure 5.](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/images/fig5.png)

## <a name="real-world-space">Real World Space</a>
AirVRCamera considers its parent transform as the tracking origin by default. However you might want to set the origin to a point in the real world. It can be done as below:
1. Check [AirVRCamera.Prefer Real World Space](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera-prefer-real-world-space)
2. Place a hand controller to a point in the real world then set its world position as the new origin via [AirVRCamera.realWorldSpace](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera-realworldspace)
3. Next, place the hand controller to any point on the forward line from the origin then set its world position as the front via [AirVRCamera.realWorldSpace](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera-realworldspace)

It is worth noting that [AirVRRealWorldSpace](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrrealworldspace) calculates and stores all positions relative to the Oculus Guardian, so the origin in the real world you set is always the same unless you change the Oculus Guardian.
