You can use [Sony mocopi trackers](https://www.sony.co.jp/en/Products/mocopi-dev/en/documents/Home/Aboutmocopi.html) for body movement motion capture in VTube Studio.

VTube Studio will convert your 3D body movement into tracking parameters that you can easily use in your 2D models, including body movement, head movement, leg movement and arm/hand movement.

This is supported on **Windows** and **macOS**.

<br>
<img src="https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/mocopi_example_dance.gif" width="690" /> 
<br>

## Example Model

The Sony mocopi team has provided an example Live2D model that is set up for VTube Studio and ready to use with all supported mocopi parameters. If you want to try out mocopi functionality or see an example model as reference for your own model, you can download it for free here:

https://www.sony.co.jp/en/Products/mocopi-dev/en/downloads/DownloadInfo.html#RAYNOS

**Note:** The model can be used freely on stream, but there may be some restrictions. Please read the _Character License Agreement_ provided before downloading the model.

## Setup

The first step is to set up your mocopi devices to send data to VTube Studio. The mocopi devices cannot directly connect to VTube Studio. You have to use the mocopi **iOS/Android** app or the Windows **PC app**.

* **iOS/Android app:** Runs on your smartphone and receives data from the mocopi trackers. Then sends that data to VTube Studio over your local network/Wifi.
  * Free.
  * More info: https://www.sony.co.jp/en/Products/mocopi-dev/en/documents/ReceiverPlugin/SendData.html

* **PC app:** Runs directly on your PC and receives data from the mocopi trackers. The [Sony mocopi sensor data receiver](https://electronics.sony.com/more/mocopi/all-mocopi/p/qmpr1) is required for this and has to be connected to your PC via USB. Also sends that data to VTube Studio over your local network (runs on same PC).
  * PC app requires monthly subscription to use USB sensor data receiver.
  * More info: https://www.sony.co.jp/en/Products/mocopi-dev/en/documents/mocopiPC/HowTo_mocopiPC.html

Generally, the way to use those apps is the same: Connect your mocopi devices, then set up the connection to VTube Studio. For the connection to VTube Studio, check your IP and selected port on the mocopi configuration page in VTube Studio. Then, put that **IP** and **port** into the 3rd party connection configuration in the mocopi app.

Then, click "start sending data" in the mocopi app and make sure the mocopi receiver is turned on in VTube Studio. You should now see that the connection has been established in VTube Studio and the mocopi tracking data should be available.

[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/mocopi_1.png]]

## Supported Parameters

By default, VTube Studio hides the mocopi tracking parameters in the tracking parameter list when setting up your model. If you want to use mocopi, make sure you turn on **"show tracking parameters"** in the mocopi config in VTube Studio.

After doing that, the following parameters will be available:

* MocopiConnected
* MocopiHipAngleZ
* MocopiAngleX
* MocopiAngleY
* MocopiAngleZ
* MocopiBodyAngleX
* MocopiBodyAngleY
* MocopiBodyAngleZ
* MocopiBodyPositionX
* MocopiBodyPositionY
* MocopiBodyPositionZ
* MocopiUpperArmLeftAngleY
* MocopiUpperArmLeftAngleZ
* MocopiUpperArmRightAngleY
* MocopiUpperArmRightAngleZ
* MocopiLowerArmLeftAngleX
* MocopiLowerArmLeftAngleY
* MocopiLowerArmLeftAngleZ
* MocopiLowerArmRightAngleX
* MocopiLowerArmRightAngleY
* MocopiLowerArmRightAngleZ
* MocopiUpperLegLeftAngleY
* MocopiUpperLegLeftAngleZ
* MocopiUpperLegRightAngleY
* MocopiUpperLegRightAngleZ
* MocopiLowerLegLeftAngleY
* MocopiLowerLegLeftAngleZ
* MocopiLowerLegRightAngleY
* MocopiLowerLegRightAngle

## Combining with Webcam/iOS/Android Tracking

## Troubleshooting & FAQ

Info: Smartphone power-saving mode


[[https://raw.githubusercontent.com/wiki/DenchiSoft/VTubeStudio/img/mocopi_battery.jpg]]