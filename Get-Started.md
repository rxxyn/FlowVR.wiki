# Get Started
### Welcome to FlowVR. <br/>
### (FlowVR only supports Shared Mode.)
The recommended Unity version is [2021.3.28](https://unity.com/releases/editor/whats-new/2021.3.28#notes). <br />
No other version is ensured to work, and using other versions could cause error.<br />

**All fields have Tooltips. This means you can hover over any of the fields if you are feeling confused or helpless.**
![image](https://github.com/user-attachments/assets/ef18f1e1-228e-4564-a380-9da0b80e32d3)
 <br/> 
**All scripts also have HelpUrls assigned. Click the question mark on the top of the script to navigate to the section for it.**
![image](https://github.com/user-attachments/assets/04bf913b-59bd-4579-af90-70c9ec187d12)<br />

**Help is also available in the [FlowVR Discord Server.](https://discord.gg/g6xQ5SyCBN)**

## Start by importing the latest .zip in [Releases](https://github.com/rxxyn/FlowVR/releases) and import it into your project.

### Make sure your project contains **NO** Photon SDKs. The .zip you will import contains Photon Fusion and Photon Voice already for easy use.<br/>

Navigate to Assets > Resources > FlowVR <br/>
Drop the `FlowVRManager.prefab` into your scene <br/>
![image](https://github.com/user-attachments/assets/31eeb8d4-b9ff-4b9d-b4c4-60cc4adfd702)
<br/>
<br/>
This is the FlowVRManager. <br/>
![image](https://github.com/user-attachments/assets/956b58e0-08a7-446d-9a1a-dbb87ef432eb) <br/>
Here you can modify the settings of the Player, Rooms, and Connecting. <br/> <br/><br/>

To allow FlowVR to make connections with Photon, click the `Navigate to Photon Settings` button as shown below.
![image](https://github.com/user-attachments/assets/2a3868ec-65a2-4f88-8274-879283cb406d)<br/><br/><br/>

To retrieve the `App Id Fusion` and `App Id Voice` values, navigate to your [Photon Dashboard](https://dashboard.photonengine.com) and create a Photon Fusion 2 and Photon Voice app.

![image](https://github.com/user-attachments/assets/18ab1aa5-99ad-4558-9c95-aaefa0dff8b3)

Copy the App Ids from the Photon Dashboard, and assign values to `App Id Fusion`, `App Id Voice`, and `Fixed Region`<br/>
.![image](https://github.com/user-attachments/assets/6c6b4833-1437-43e6-9e29-c41bf7332e32)<br/><br/>
A list of regions for Fusion 2 can be found [here.](https://doc.photonengine.com/fusion/current/manual/connection-and-matchmaking/regions) <br/><br/>

### FlowVR is now ready to connect to your Photon apps.

<br/>

Assign the Head, Left Hand, and Right Hand fields to GameObjects in your scene. This can be objects on a rig, static objects, or anything you want. The head and hands on the network player will follow the positions and rotations of these fields.<br/>
![image](https://github.com/user-attachments/assets/8988cc4a-6494-474e-a327-25f7df81919e) <br/>
<br/>

**You can change these values, but it's probably better to keep them as they are. <br/>**
![image](https://github.com/user-attachments/assets/fbf81af3-1cb5-41ff-8225-9c0f47c33157) <br/>
`Default Color` is the color the Player will default to if they don't have one saved, or ran into a error configuring theirs.<br/>
`Default Name` is the string that will be built off to construct a username with if the Player doesn't have one saved, or ran into a error configuring theirs.<br/>
`Max Player Count` is the amount of people that can connect to a single room. <br/>
`Default Queue` is the queue the Player will join if there was a error when passing a custom queue to `JoinRandomRoom()` or `JoinPrivateRoom()` <br/><br/>

**You should not switch the values of `Runner and Voice` and `Player Prefab`, unless you know what your doing. <br/>**
![image](https://github.com/user-attachments/assets/575c8219-d71b-4ed4-9b4f-dd892bdcb2e0)<br/>
`Connect On Awake` decides if the game will automatically put the player into a lobby or not when the game starts.

## Your FlowVR Manager is now ready!
The wiki contains other sections about how to customize your player, how data is saved, and how to join rooms.<br/>
To view a sample scene of FlowVR and how to use it, navigate to FlowVR > Sample > FlowVR Sample,

### [Player Customization](https://github.com/rxxyn/FlowVR/wiki/Player-Customization) <br/>
### [Player Movement and Synchronization](https://github.com/rxxyn/FlowVR/wiki/Player-Movement-and-Synchronization)<br/>
### [Player Data Saving](https://github.com/rxxyn/FlowVR/wiki/Player-Data-Saving)
### [Rooms](https://github.com/rxxyn/FlowVR/wiki/Rooms)
### [Scenes](https://github.com/rxxyn/FlowVR/wiki/Scenes)
### [Authentication](https://github.com/rxxyn/FlowVR/wiki/Authentication)