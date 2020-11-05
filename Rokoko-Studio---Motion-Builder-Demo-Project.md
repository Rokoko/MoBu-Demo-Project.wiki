<h1 align="center">Rokoko Studio - Motion Builder Demo Project</h1>

[Rokoko Studio](https://www.rokoko.com/en/products/studio) is a powerful and intuitive software for recording, visualizing and exporting motion capture.

This Demo project let's you start up a scene with a character already set up for Rokoko Studio live streaming for you to test out and learn how the Rokoko Studio Live works. 

---

## Requirements
- Motion Builder 2018, 2019 and 2020
- Rokoko Studio 1.18.0b

## Featured in this demo project
- A charecter set up for body, finger and face data streaming from Rokoko Studio
- Virtual camera setup
- Props ready to add to your tracker inside Rokoko Studio

If you want to learn more about the basics of setting up your own character for streaming from Rokoko Studio to Motion Builder, take a look at the **Rokoko Studio Live Plugin for Motion Builder documentation**: https://github.com/Rokoko/rokoko-studio-live-unreal-engine/wiki/Rokoko-Studio-Live-Plugin-for-Unreal-Engine
 
---

## Getting Started for Streaming

###Install the plugin

Go to this GitHub link and downlaod all the files:
https://github.com/Rokoko/rokoko-studio-live-mobu/releases/tag/2.0

Now run the **Setup_RokokoMoBu_2020_0.exe** and install. 

*NB! If you have motion builder running, it will ask you to close it. So remember to save before.*

<img src="Images/InstallFile.PNG">

###Setup the character

Inside Motion Builder drag in the demoscene.fbx file and click **fbx open** and select **All takes**.
Now in the scene there should be the mime character, a "Rokoko actor" and a "Rokoko prop".
The only thing you need to do to stream  

![](https://github.com/Rokoko/rokoko-studio-live-mobu/raw/master/Images/devices.PNG)

Under the Navigator panel, click on the **Model binding** drodown and choose **Create**.

![](https://github.com/Rokoko/rokoko-studio-live-mobu/raw/master/Images/create.PNG)

Inside Rokoko Studio, click on the **Start Live Stream** and activate the **Motion Builder** **Streaming panel**. Inside Motion Builder insert your **Rokoko Actor Name** from studio into the **Suit Name** field in the navigator. Then click on the online button to start live streaming in Motion Builder. 

*NB! Remember streaming is a Pro feature in studio*

![](https://github.com/Rokoko/rokoko-studio-live-mobu/raw/master/Images/Rokoko%20Streaming.PNG)

To record the live streaming data from Studio, you need to click on Characterize in the navigator under Utility and then click **Recording.** Over the timeline click on the round **recording button**. When you are ready to record then hit **play**.  

![](https://github.com/Rokoko/rokoko-studio-live-mobu/raw/master/Images/Recording.PNG)

Now turn off Recording and live in the Navigator, and then you can play your recording in the timeline. 

## Face Data streaming

To set up face data in motion Builder, import your character with all 52 blendshapes. The blendshapes have to match the the standard ARKit naming listed here:

- eyeBlinkLeft
- eyeLookDownLeft
- eyeLookInLeft
- eyeLookOutLeft
- eyeLookUpLeft
- eyeSquintLeft
- eyeWideLeft
- eyeBlinkRight
- eyeLookDownRight
- eyeLookInRight
- eyeLookOutRight
- eyeLookUpRight
- eyeSquintRight
- eyeWideRight
- jawForward
- jawLeft
- jawRight
- jawOpen
- mouthClose
- mouthFunnel
- mouthPucker
- mouthLeft
- mouthRight
- mouthSmileLeft
- mouthSmileRight
- mouthFrownLeft
- mouthFrownRight
- mouthDimpleLeft
- mouthDimpleRight
- mouthStretchLeft
- mouthStretchRight
- mouthRollLower
- mouthRollUpper
- mouthShrugLower
- mouthShrugUpper
- mouthPressLeft
- mouthPressRight
- mouthLowerDownLeft
- mouthLowerDownRight
- mouthUpperUpLeft
- mouthUpperUpRight
- browDownLeft
- browDownRight
- browInnerUp
- browOuterUpLeft
- browOuterUpRight
- cheekPuff
- cheekSquintLeft
- cheekSquintRight
- noseSneerLeft
- noseSneerRight
- tongueOut

To read more about the ARKit look at this site: [https://developer.apple.com/documentation/arkit/arfaceanchor/blendshapelocation](https://developer.apple.com/documentation/arkit/arfaceanchor/blendshapelocation)

Now select your character mesh and click on **Map Face** in the Navigator panel. If the naming is right, a popup should appear saying **"Mapped 52 of 52 shapes".**

![](https://github.com/Rokoko/rokoko-studio-live-mobu/raw/master/Images/mapFace.PNG) ![](https://github.com/Rokoko/rokoko-studio-live-mobu/raw/master/Images/Pupop.PNG)

Now when you click **Live** and **Online** in the Navigator, the face animation should start streaming form Rokoko Studio. 

![](https://github.com/Rokoko/rokoko-studio-live-mobu/raw/master/Images/FaceTracking.PNG)

## Props and virtual camera

(....)

