## Raspberry PI OS Lite installation

Download the imager tool from here: https://www.raspberrypi.com/software/

<img width="680" alt="image" src="https://user-images.githubusercontent.com/344467/236745236-fd41b7da-74d1-4426-b29d-70a3f32548f5.png">

Under 'Operating System' choose 'Raspberry PI Other' and then 'Raspberry PI OS Lite (64-bit)'

<img width="682" alt="image" src="https://user-images.githubusercontent.com/344467/236745369-1bdfdc7b-77c3-454f-ae00-be8746cb20f9.png">

<img width="682" alt="image" src="https://user-images.githubusercontent.com/344467/236745451-2f7aa0f7-4ec9-41ab-aa93-e67c050690a0.png">

Then back on the main screen - click on the settings icon and then:

* Make sure SSH is enabled
* Your wifi details are configured correctly

<img width="680" alt="image" src="https://user-images.githubusercontent.com/344467/236754420-b6a58781-92f0-4efc-8c22-b4bdf030f3c6.png">

<img width="688" alt="image" src="https://user-images.githubusercontent.com/344467/236750238-bbe6ed25-006b-4170-af1f-7f91a0e67f49.png">

<img width="681" alt="image" src="https://user-images.githubusercontent.com/344467/236750409-2643f3cb-6a56-4c0e-bc2a-988431e2db30.png">

Save the settings and then choose your sd card and write to it.

## SSH into the device

When the writing is done, you can take out your SD card and put it into your raspberry pi and power it up.

If you have a screen and keyboard connected to the PI:
* you will see the initial installation going on the pi 
* run the installation commands for Randy in there

If you don't have a screen and keyboard you can use SSH to log into the raspberry pi
* find your raspberry pi's IP address on the network device list (on your wifi router panel or on an app such as [Fing](https://play.google.com/store/apps/details?hl=en&id=com.overlook.android.fing)). 
* Open terminal or putty and connect to pi@[pi ip address] (for example pi@192.168.86.86) and use 'raspberry' as the password.