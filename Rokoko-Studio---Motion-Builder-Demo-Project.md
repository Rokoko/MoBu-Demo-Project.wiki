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

If you want to learn more about the basics of setting up your own character for streaming from Rokoko Studio to Motion Builder, take a look at the **Rokoko Studio Live Plugin for Motion Builder documentation**: https://github.com/Rokoko/rokoko-studio-live-mobu/wiki/Rokoko-Studio-Live-Plugin-for-Motion-Builder
 
---

## Getting Started for Streaming

### Install the plugin

Go to this GitHub link and downlaod all the files:
https://github.com/Rokoko/rokoko-studio-live-mobu/releases/tag/2.0

Now run the **Setup_RokokoMoBu_2020_0.exe** and install. 

*NB! If you have motion builder running, it will ask you to close it. So remember to save before.*

<img src="Images/InstallFile.PNG">

### Setup the character

Inside Motion Builder drag in the demoscene.fbx file and click **fbx open** and select **All takes**.

Now in the scene, there should be the mime character, a "Rokoko actor" and a "Rokoko prop". The only thing you need to do to stream is to insert your Rokoko Actor Name by clicking on the **Rokoko Actor** under **Devices** in the **Navigator**.
 
Then click on the Online tab and the mime character should stream data from Rokoko studio with both face and body data.

![](https://github.com/Rokoko/MoBu-Demo-Project/blob/main/Images/ActorName.PNG?raw=true)

If you have a virtual camera or a prop in Rokoko Studio you can click on the "Rokoko Prop" under **Devices** in the **Navigator**.Now click online and live. Then you should be able to choose what prop or camera you want to stream to from Rokoko Studio. 

![](https://github.com/Rokoko/MoBu-Demo-Project/blob/main/Images/Prop.PNG?raw=true)
