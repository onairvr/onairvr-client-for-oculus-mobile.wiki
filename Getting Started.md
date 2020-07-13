There are two ways to get started using onAirVR Client : building the official onAirVR app, or your own client app.

<br>

## Build the official onAirVR app
1. Switch *Platform* to "Android" and *Texture Compression* to "ASTC" in Build Settings.
2. Build the project to APK file.

![Figure 1.](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/images/fig1.png)

4. Install the APK to your Oculus Quest.
5. Execute an onAirVR content program on your PC.
6. Run the installed app on your Oculus Quest.
7. Enter the IP address of your desktop and click Play button.

![Figure 2.](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/images/fig2.png)

8. Have fun!

<br>

## Build your own client app

1. Setup your Oculus Quest VR project.
2. Add [AirVRCamera](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/API-References#airvrcamera) component to the main VR camera.

![Figure 3.](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/images/fig3.png)

3. Write scripts to connect to your PC on which an onAirVR content program is running.
```c#
void Awake() {
    AirVRClient.Delegate = this;
}

void Start() {
    string address = "192.168.0.0"; // IP Address of your PC
    int port = 9090; // Port of onAirVR content program (9090 by default)
    
    AirVRClient.Connect(address, port);
}

// implements AirVRClient.EventHandler
public void AirVRClientConnected() {
    AirVRClient.Play();
}

public void AirVRClientFailed(string reason) {}
public void AirVRClientPlaybackStarted() {}
public void AirVRClientPlaybackStopped() {}
public void AirVRClientDisconnected() {}
public void AirVRClientUserDataReceived(byte[] userData) {}
```

4. Build your project to APK file, then install it to your Oculus mobile device.

![Figure 1.](https://github.com/onairvr/onairvr-client-for-oculus-mobile/wiki/images/fig1.png)

5. Execute an onAirVR content program on your PC.
6. Run the installed app on your Oculus Quest.
7. Have fun!
